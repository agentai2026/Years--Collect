---
title: "日常开发经常自用的Redis工具类"
published: 2026-12-03
description: "我经常用的一个 Redis 工具类，基于 RedisTemplate 和 StringRedisTemplate 做了双层封装，对象的增删改查、TTL 重置、按前缀批量删除和获取、还有消息发布这些常用操作基本都齐了，每个方法都做了空校验和异常兜底，失败就返回 false 或空集合，不会往外抛异常，有介意 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "dibaotianxing"
sourceLink: "https://www.52pojie.cn/thread-2140896-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140896-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

我经常用的一个 Redis 工具类，基于 RedisTemplate 和 StringRedisTemplate 做了双层封装，对象的增删改查、TTL 重置、按前缀批量删除和获取、还有消息发布这些常用操作基本都齐了，每个方法都做了空校验和异常兜底，失败就返回 false 或空集合，不会往外抛异常，有介意的自己做逻辑处理。做了一个简单的适合单机部署的延迟双删——先删缓存、再用线程池延迟几百毫秒删第二次，配合数据库更新解决缓存一致性问题。 List 类型存取用 ObjectMapper 加 TypeReference 手动序列化，绕开了泛型擦除的坑，反序列化失败还会自动清掉脏数据。这个了注入@Resource就能用。

[Java] *纯文本查看* *复制代码*
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.annotation.Resource;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;

import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

/**
 * Redis工具类
 */
@Slf4j
@Component
public class RedisUtil {
    // 创建延时双删线程池
    private static final ScheduledExecutorService DELAY_DELETE_EXECUTOR = Executors.newScheduledThreadPool(5);

    @Resource
    private RedisTemplate redisTemplate;

    @Resource
    private StringRedisTemplate stringRedisTemplate;

    private final ObjectMapper objectMapper = new ObjectMapper();

    /**
     * 向频道发布消息
     * [url=home.php?mod=space&uid=952169]@Param[/url] channel   频道
     * @param message   消息
     * [url=home.php?mod=space&uid=155549]@Return[/url] true成功 false失败
     */
    public boolean publish(String channel, Object message) {
        if (!StringUtils.hasText(channel)) {
            return false;
        }
        try {
            redisTemplate.convertAndSend(channel, message);
//            log.info("发送消息成功，channel:{}, message:{}", channel, message);
            return true;
        } catch (Exception e) {
            log.error("发送消息失败，channel:{}, message:{}", channel, message, e);
        }
        return false;
    }

    /**
     * 获取存储的对象
     *
     * @param key key
     * @param  对象类型
     * @return 对象
     */
    @SuppressWarnings("unchecked")
    public  T getObject(String key) {
        if (!StringUtils.hasText(key)) {
            return null;
        }
        return (T) redisTemplate.opsForValue().get(key);
    }

    /**
     * 存入对象类型数据
     *
     * @param key   redis key
     * @param value redis value
     * @param    对象类型
     */
    public  boolean setObject(String key, T value) {
        return setObject(key, value, 0);
    }

    /**
     * 存入对象类型数据，设置存储时间
     *
     * @param key   key
     * @param value value
     * @param time  存放时间（秒）
     * @param    对象类型
     */
    public  boolean setObject(String key, T value, long time) {
        if (!StringUtils.hasText(key) || value == null) {
            return false;
        }
        if (time == 0) {
            redisTemplate.opsForValue().set(key, value);
        } else {
            redisTemplate.opsForValue().set(key, value, time, TimeUnit.SECONDS);
        }
        return true;
    }

    /**
     * 重置 key 的 TTL（过期时间）
     *
     * @param key  key
     * @param time 过期时间（秒）
     * @return 是否成功
     */
    public boolean resetKeyTTL(String key, long time) {
        if (!StringUtils.hasText(key)) {
            return false;
        }
        // expire 返回 Boolean，true 表示设置成功，false 表示 key 不存在
        Boolean result = redisTemplate.expire(key, time, TimeUnit.SECONDS);
        return Boolean.TRUE.equals(result);
    }

    /**
     * 根据 key 清除缓存
     *
     * @param key key
     * @return 是否成功
     */
    public boolean removeObj(String key) {
        if (!StringUtils.hasText(key)) {
            return false;
        }
        redisTemplate.delete(key);
        return true;
    }

    /**
     * 根据前缀批量删除 key
     *
     * @param prefix key 前缀
     * @return 是否成功
     */
    public boolean removeByPrefix(String prefix) {
        if (!StringUtils.hasText(prefix)) {
            return false;
        }
        try {
            // 使用 keys 命令获取所有匹配前缀的 key
            Set keys = redisTemplate.keys(prefix + "*");
            if (keys != null && !keys.isEmpty()) {
                redisTemplate.delete(keys);
//                log.info("根据前缀删除 Redis key 成功，prefix: {}, 删除数量：{}", prefix, keys.size());
                return true;
            }
            log.debug("未找到匹配前缀的 Redis key，prefix: {}", prefix);
            return true;
        } catch (Exception e) {
            log.error("根据前缀删除 Redis key 失败，prefix: {}", prefix, e);
            return false;
        }
    }

    /**
     * 根据前缀批量获取 key
     *
     * @param prefix key 前缀
     * @param     对象类型
     * @return 返回数组
     */
    @SuppressWarnings("unchecked")
    public  List getByPrefix(String prefix) {
        if (!StringUtils.hasText(prefix)) {
            return new ArrayList<>();
        }
        try {
            // 使用 keys 命令获取所有匹配前缀的 key
            Set keys = redisTemplate.keys(prefix + "*");
            if (keys != null && !keys.isEmpty()) {
                List values = redisTemplate.opsForValue().multiGet(keys);
//                log.info("根据前缀获取 Redis key 成功，prefix: {}, 获取数量：{}", prefix, values != null ? values.size() : 0);
                return values != null ? (List) values : new ArrayList<>();
            }
            log.debug("未找到匹配前缀的 Redis key，prefix: {}", prefix);
            return new ArrayList<>();
        } catch (Exception e) {
            log.error("根据前缀获取 Redis key 失败，prefix: {}", prefix, e);
            return new ArrayList<>();
        }
    }

    // 延迟双删
    public void removeObjDelayDouble(String key, long times) {
        // 第一次删除缓存
        this.removeObj(key);

        // 延时第二次删除
        DELAY_DELETE_EXECUTOR.schedule(() -> {
            try {
                this.removeObj(key);
//                log.info("延时双删成功，key: {}", key);
            } catch (Exception e) {
                log.error("延时双删异常", e);
            }
        }, times, TimeUnit.MILLISECONDS); // 推荐500ms-1000ms
    }

    /**
     * 获取 List 类型缓存（使用 StringRedisTemplate + ObjectMapper 手动反序列化，避免泛型擦除问题）
     *
     * @param key     redis key
     * @param typeRef 泛型类型引用
     * @param      元素类型
     * @return 列表，缓存 miss 返回 null
     */
    public  List getList(String key, TypeReference> typeRef) {
        if (!StringUtils.hasText(key)) {
            return null;
        }
        try {
            String rawJson = stringRedisTemplate.opsForValue().get(key);
            if (rawJson == null) {
                return null;
            }
            return objectMapper.readValue(rawJson, typeRef);
        } catch (Exception e) {
            log.warn("[RedisUtil] List反序列化失败，key={}", key, e);
            stringRedisTemplate.delete(key);
            return null;
        }
    }

    /**
     * 存入 List 类型缓存（使用 StringRedisTemplate + ObjectMapper 手动序列化）
     *
     * @param key   redis key
     * @param value 列表数据
     * @param time  过期时间（秒），0 表示永不过期
     * @param    元素类型
     * @return true 成功
     */
    public  boolean setList(String key, List value, long time) {
        if (!StringUtils.hasText(key) || value == null) {
            return false;
        }
        try {
            String json = objectMapper.writeValueAsString(value);
            if (time > 0) {
                stringRedisTemplate.opsForValue().set(key, json, time, TimeUnit.SECONDS);
            } else {
                stringRedisTemplate.opsForValue().set(key, json);
            }
            return true;
        } catch (Exception e) {
            log.error("[RedisUtil] List序列化失败，key={}", key, e);
            return false;
        }
    }
}

---

[查看原文](https://www.52pojie.cn/thread-2140896-1-1.html)
