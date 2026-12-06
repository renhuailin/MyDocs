SQLite Notes
---


# 1. 创建数据库

sqlite3后面接一个名称，就会自动创建一个数据库

```
sqlite3 example.db
```

# 1. 自增列

根据[SQLite的文档](https://www.sqlite.org/faq.html#q1),如果一个列被定义为`INTEGER PRIMARY KEY`，那它就是自增列了，你在插入数据时，给这个列`NULL`值就可以了。当然也你可以手工指定要插入的值。

# 2. 命令行

To display column attributes, enter `.headers ON`. 
To display rows in column style, enter `.mode column`. 

```
sqlite> select * from servers;
id          group_name  host           name        port        username    tags        comment     created_at  modified_at
----------  ----------  -------------  ----------  ----------  ----------  ----------  ----------  ----------  -----------
1           default     10.218.128.38  k8s-slave1  22          ubuntu      k8s,ubuntu  k8s slave1
```

# 3. Swift 例子

https://www.raywenderlich.com/385-sqlite-with-swift-tutorial-getting-started#toc-anchor-013



# 优化

## WAL
- 开启 **WAL (Write-Ahead Logging) 模式**。
    - `PRAGMA journal_mode=WAL;`
    - 这样可以实现“读写并发”，即使你在写入新 ID，也不会阻塞其他线程读取旧 ID。

## 内存缓存
如果你觉得磁盘 IO 还是慢，可以在初始化 SQLite 连接时设置： `PRAGMA synchronous = OFF;PRAGMA cache_size = -2000;` (使用约 2MB 内存作为文件缓存)

这样，SQLite 会利用操作系统的 Page Cache 自动把最常用的数据留在内存里。**你得到了内存表的速度，同时保留了磁盘表的持久性。**