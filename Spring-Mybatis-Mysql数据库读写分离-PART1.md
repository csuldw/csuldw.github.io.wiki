---
layout: post
date: 2018-03-13 00:12
title: "Spring+Mybatis+Mysql数据库读写分离"
categories: ML
tag: 
    - 读写分离
    - 主从分离
    - Spring
    - MySql
comment: true
---

## 背景介绍

通常，在与数据库进行交互时，对数据库的操作都是“读多写少”，一方面，对数据库读取数据的压力比较大；另一方面，如果数据库分布在国内，那么在国外访问项目的时候，如果查询的接口较多，那么直接访问国内的数据库会大大的降低访问性能。因此，为了提升数据访问速度，缓解数据库的压力，我们可以在国外的服务器也安装一个mysql，部署一个项目，两个mysql进行主从配置，那么对于接口就需要采用读写分离策略，其基本思想是：将数据库分为主库和从库，主库只有一个，从库可有多个，主库主要负责写入数据，而从库则负责读取数据。

<!-- more -->

要求：

1. 主从一致：读库和写库的数据一致；
2. 写走主库：写数据必须写到写库；
3. 读走从库：读数据必须到读库；

本文针对读写分离使用的方法是基于应用层实现，对原有代码的改动量较小，只是对配置文件进行了修改，下面来看具体实现。


## 原理

SSM框架将后台划分成了Dao、Service、Mapper层，读写分离的原理是在进入Service/Dao（具体哪一层，看配置项）之前，使用AOP来判断请求是前往写库还是读库，判断依据可以根据方法名判断，比如说以query、find、get等开头的就走读库，其他的走写库。

## 实现

### 定义动态数据源

实现通过集成Spring提供的AbstractRoutingDataSource，只需要实现determineCurrentLookupKey方法即可，由于DynamicDataSource是单例的，线程不安全的，所以采用ThreadLocal保证线程安全，由DynamicDataSourceHolder完成。

1.DynamicDataSource.java

```java
package com.test.dlab.aop.aspect;

import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;

/**
 *
 * 定义动态数据源，实现通过集成Spring提供的AbstractRoutingDataSource，
 * 只需要实现determineCurrentLookupKey方法即可
 * 由于DynamicDataSource是单例的，线程不安全的，所以采用ThreadLocal保证线程安全，
 * 由DynamicDataSourceHolder完成。
 * 
 * @author liudiwei 2018年3月12日
 *
 */
public class DynamicDataSource extends AbstractRoutingDataSource
{
    @Override
    protected Object determineCurrentLookupKey()
    {
        // 使用DynamicDataSourceHolder保证线程安全，并且得到当前线程中的数据源key
        return DynamicDataSourceHolder.getDataSourceKey();
    }
}
```

下面定义DynamicDataSourceHolder类，使用ThreadLocal技术来记录当前线程中的数据源的key。

2.DynamicDataSourceHolder.java


```java
package com.test.dlab.aop.aspect;

import org.apache.log4j.Logger;

/**
 * 
 * @author liudiwei 2018年3月12日 使用ThreadLocal技术来记录当前线程中的数据源的key
 *
 */
public class DynamicDataSourceHolder
{
    private static Logger log = Logger.getLogger(DynamicDataSource.class);

    // 写库对应的数据源key
    private static final String MASTER = "master";
    // 读库对应的数据源key
    private static final String SLAVE = "slave";

    // 使用ThreadLocal记录当前线程的数据源key
    private static final ThreadLocal<String> holder = new ThreadLocal<String>();

    /**
     * 设置数据源key
     * 
     * @param key
     */
    public static void setDataSourceKey(String key)
    {
        holder.set(key);
    }

    /**
     * 获取数据源key
     * 
     * @return
     */
    public static String getDataSourceKey()
    {
        return holder.get();
    }

    /**
     * 标记写库
     */
    public static void markAsMaster()
    {
        setDataSourceKey(MASTER);
    }

    /**
     * 标记读库
     */
    public static void markAsSlave()
    {
        setDataSourceKey(SLAVE);
    }

    public static void clearDataSource()
    {
        log.info("移除clearDataSource");
        holder.remove();
    }
}

```

## 定义数据源的AOP切面

定义数据源的AOP切面，通过该Service的方法名判断是应该走读库还是写库。

### DataSourceAspect.java

```java
package com.test.dlab.aop.aspect;

import org.apache.log4j.Logger;
import org.aspectj.lang.JoinPoint;

/**
 * 定义数据源的AOP切面，通过该Service的方法名判断是应该走读库还是写库
 * 
 * @author liudiwei 2018年3月12日
 *
 */
public class DataSourceAspect
{

    private static final Logger log = Logger.getLogger(DataSourceAspect.class);

    /**
     * 在进入Service方法之前执行
     * 
     * @param point
     *            切面对象
     */
    public void before(JoinPoint point)
    {
        // 获取到当前执行的方法名
        String methodName = point.getSignature().getName();
        if (isSlave(methodName))
        {
            // 标记为读库
            DynamicDataSourceHolder.markAsSlave();
        }
        else
        {
            // 标记为写库
            DynamicDataSourceHolder.markAsMaster();
        }
    }

    /**
     * 判断是否为读库
     * 
     * @param methodName
     * @return
     * 
     */
    private Boolean isSlave(String methodName)
    {
        log.info("根据Service方法名前缀判断是否走从库.");
        return org.apache.commons.lang3.StringUtils.startsWithAny(methodName, "query", "quer", "find", "get");
    }
}

```


### 优化后的Aspect 

DataSourceAspect2.java

```java
package com.test.dlab.aop.aspect;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import org.apache.commons.lang3.StringUtils;
import org.apache.log4j.Logger;
import org.aspectj.lang.JoinPoint;
import org.springframework.transaction.interceptor.NameMatchTransactionAttributeSource;
import org.springframework.transaction.interceptor.TransactionAttribute;
import org.springframework.transaction.interceptor.TransactionAttributeSource;
import org.springframework.transaction.interceptor.TransactionInterceptor;
import org.springframework.util.PatternMatchUtils;
import org.springframework.util.ReflectionUtils;

import java.lang.reflect.Field;

/**
 * 定义数据源的AOP切面，通过该Dao的方法名判断是应该走读库还是写库
 * 
 * @author liudiwei 2018年3月12日
 *
 */
public class DataSourceAspect2
{
    private static final Logger log = Logger.getLogger(DataSourceAspect.class);

    private List<String> slaveMethodPattern = new ArrayList<String>();

    private static final String[] defaultSlaveMethodStart = new String[] { "quer", "find", "get" };

    private String[] slaveMethodStart;

    /**
     * 读取事务管理中的策略
     * 
     * @param txAdvice
     * @throws Exception
     */
    @SuppressWarnings("unchecked")
    public void setTxAdvice(TransactionInterceptor txAdvice) throws Exception
    {
        if (txAdvice == null)
        {
            log.info("没有配置事务管理策略");
            return;
        }
        // 从txAdvice获取到策略配置信息
        TransactionAttributeSource transactionAttributeSource = txAdvice.getTransactionAttributeSource();
        if (!(transactionAttributeSource instanceof NameMatchTransactionAttributeSource))
        {
            return;
        }
        // 使用反射技术获取到NameMatchTransactionAttributeSource对象中的nameMap属性值
        NameMatchTransactionAttributeSource matchTransactionAttributeSource = (NameMatchTransactionAttributeSource) transactionAttributeSource;
        Field nameMapField = ReflectionUtils.findField(NameMatchTransactionAttributeSource.class, "nameMap");

        log.info("nameMapField AAAAA:" + nameMapField);

        nameMapField.setAccessible(true); // 设置该字段可访问
        // 获取nameMap的值
        Map<String, TransactionAttribute> map = (Map<String, TransactionAttribute>) nameMapField
                .get(matchTransactionAttributeSource);
        // 遍历nameMap
        for (Map.Entry<String, TransactionAttribute> entry : map.entrySet())
        {
            log.info("entity结果:" + entry.toString());
            // 判断之后定义了ReadOnly的策略才加入到slaveMethodPattern
            if (!entry.getValue().isReadOnly())
            {
                continue;
            }
            slaveMethodPattern.add(entry.getKey());
        }
    }

    /**
     * 在进入Service方法之前执行
     * 
     * @param point
     *            切面对象
     */
    public void before(JoinPoint point)
    {
        // 获取到当前执行的方法名
        String methodName = point.getSignature().getName();
        log.info("方法名称：" + methodName);
        boolean isSlave = false;
        if (slaveMethodPattern.isEmpty())
        {
            log.info("当前Spring容器中没有配置事务策略，采用方法名匹配方式");
            isSlave = isSlave(methodName);
        }
        else
        {
            log.info("使用策略规则匹配");
            for (String mappedName : slaveMethodPattern)
            {
                if (isMatch(methodName, mappedName))
                {
                    isSlave = true;
                    break;
                }
            }
        }
        if (isSlave)
        {
            log.info("标记为读库");
            DynamicDataSourceHolder.markAsSlave();
        }
        else
        {
            log.info("标记为写库");
            DynamicDataSourceHolder.markAsMaster();
        }
    }

    public void after(JoinPoint point)
    {
        DynamicDataSourceHolder.clearDataSource();
    }

    /**
     * 判断是否为读库
     * 
     * @param methodName
     * @return
     */
    private Boolean isSlave(String methodName)
    {
        log.info("根据Dao方法名前缀判断是否走从库.");
        return StringUtils.startsWithAny(methodName, getSlaveMethodStart());
    }

    /**
     * 通配符匹配
     * 
     * Return if the given method name matches the mapped name.
     * <p>
     * The default implementation checks for "xxx*", "*xxx" and "*xxx*" matches,
     * as well as direct equality. Can be overridden in subclasses.
     * 
     * @param methodName
     *            the method name of the class
     * @param mappedName
     *            the name in the descriptor
     * @return if the names match
     * @see org.springframework.util.PatternMatchUtils#simpleMatch(String,
     *      String)
     */
    protected boolean isMatch(String methodName, String mappedName)
    {
        return PatternMatchUtils.simpleMatch(mappedName, methodName);
    }

    /**
     * 用户指定slave的方法名前缀
     * 
     * @param slaveMethodStart
     */
    public void setSlaveMethodStart(String[] slaveMethodStart)
    {
        this.slaveMethodStart = slaveMethodStart;
    }

    public String[] getSlaveMethodStart()
    {
        if (this.slaveMethodStart == null)
        {
            // 没有指定，使用默认
            return defaultSlaveMethodStart;
        }
        return slaveMethodStart;
    }

}
```
