# Learning Roadmap: MongoDB - Document Database for Modern Applications

## Your Learning Journey

Master **MongoDB** - the leading NoSQL database used by millions of applications worldwide. Essential for modern web development and data engineering.

## What is MongoDB?

**MongoDB** is a document-oriented NoSQL database that stores data in JSON-like documents. Unlike traditional SQL databases (rows and tables), MongoDB uses flexible schemas.

### Why MongoDB?
- 🚀 **Popular**: Used by 39K+ customers (Uber, eBay, Adobe)
- 📄 **Flexible**: Schema-less design (no migrations!)
- ⚡ **Fast**: Optimized for read-heavy workloads
- 📈 **Scalable**: Built-in sharding
- 💼 **Job Market**: High demand skill

### MongoDB vs PostgreSQL

| Feature | MongoDB | PostgreSQL |
|---------|---------|------------|
| Data Model | Documents (JSON) | Rows (tables) |
| Schema | Flexible | Strict |
| Joins | $lookup (limited) | Full SQL joins |
| Scaling | Horizontal (sharding) | Vertical mainly |
| Use Case | Catalogs, profiles, CMS | Transactions, analytics |

**When to use MongoDB**:
- Product catalogs (e-commerce)
- User profiles and personalization
- Content management systems
- Real-time analytics dashboards
- IoT data (time-series)

**When to use PostgreSQL**:
- Financial transactions (ACID critical)
- Complex reporting with joins
- Structured, well-defined data

## Prerequisites (Week 0)

### Knowledge
- [ ] JSON understanding
- [ ] Basic database concepts (CRUD)
- [ ] Command line basics
- [ ] Completed Kafka basics (messaging concepts help)

### Tools to Install
- [ ] MongoDB Community Edition
- [ ] MongoDB Compass (GUI)
- [ ] mongosh (MongoDB Shell)
- [ ] Python with pymongo (or Node.js with mongoose)

**Time**: 1-2 hours
**Cost**: $0 (Community Edition is free)

## Phase 1: MongoDB Fundamentals (Week 1-2)

### Goal
Learn MongoDB basics - CRUD operations and document modeling.

### Exercises
1. **Exercise 01: Installation & First Database** ⭐ START HERE
   - Install MongoDB
   - Start mongod server
   - Connect with mongosh
   - Create database and collection
   - Insert your first document
   - **Time**: 2-3 hours
   - **Cost**: $0

2. **Exercise 02: CRUD Operations**
   - **Create**: insertOne, insertMany
   - **Read**: find, findOne, filters
   - **Update**: updateOne, updateMany, $set, $inc
   - **Delete**: deleteOne, deleteMany
   - **Time**: 3-4 hours
   - **Example**: Build a blog post system

3. **Exercise 03: Query Operators**
   - Comparison: $eq, $gt, $lt, $in, $nin
   - Logical: $and, $or, $not
   - Element: $exists, $type
   - Array: $all, $elemMatch, $size
   - **Time**: 3-4 hours
   - **Practice**: Query e-commerce product catalog

4. **Exercise 04: Document Modeling** ⭐ CRITICAL
   - Embed vs Reference
   - One-to-One relationships
   - One-to-Many relationships
   - Many-to-Many relationships
   - **Time**: 4-5 hours
   - **Key Skill**: This is where MongoDB is different!

5. **Exercise 05: Data Types & Validation**
   - String, Number, Boolean, Date, ObjectId
   - Arrays and nested documents
   - Schema validation rules
   - Required fields and defaults
   - **Time**: 2-3 hours

### Checkpoint
- [ ] Can perform all CRUD operations
- [ ] Understand document modeling patterns
- [ ] Know when to embed vs reference
- [ ] Comfortable with query operators

**Total Time**: 14-19 hours

## Phase 2: Indexing & Performance (Week 3)

### Goal
Optimize queries with indexes and understand performance.

### Exercises
6. **Exercise 06: Indexes Fundamentals**
   - Single field indexes
   - Compound indexes
   - Multikey indexes (arrays)
   - Text indexes (full-text search)
   - **Time**: 3-4 hours
   - **Impact**: 100x query speedup!

7. **Exercise 07: Query Performance**
   - explain() method
   - executionStats
   - Index selectivity
   - Index intersection
   - **Time**: 3-4 hours
   - **Tool**: Learn to read explain output

8. **Exercise 08: Aggregation Framework** ⭐ POWERFUL
   - $match, $group, $project
   - $lookup (joins)
   - $unwind (arrays)
   - $sort, $limit, $skip
   - Pipeline optimization
   - **Time**: 5-6 hours
   - **Use Case**: Analytics queries!

9. **Exercise 09: Index Strategies**
   - Covered queries
   - Index hints
   - Partial indexes
   - TTL indexes (auto-expire documents)
   - **Time**: 3-4 hours

10. **Exercise 10: Performance Monitoring**
    - MongoDB Compass performance tab
    - Database profiler
    - Slow query logs
    - currentOp() for active queries
    - **Time**: 2-3 hours

### Checkpoint
- [ ] Can identify slow queries
- [ ] Know which indexes to create
- [ ] Understand aggregation pipelines
- [ ] Can optimize performance

**Total Time**: 16-21 hours

## Phase 3: Replication & High Availability (Week 4)

### Goal
Set up replica sets for production reliability.

### Exercises
11. **Exercise 11: Replica Set Setup**
    - Primary, Secondary, Arbiter concepts
    - Create 3-node replica set locally
    - Connection strings
    - Write concern and read preference
    - **Time**: 4-5 hours
    - **Critical**: Production MongoDB needs this!

12. **Exercise 12: Failover & Elections**
    - Automatic failover
    - Priority and votes
    - Simulate primary failure
    - Recover from failure
    - **Time**: 3-4 hours

13. **Exercise 13: Read Preferences**
    - primary (default)
    - primaryPreferred
    - secondary (read replicas)
    - secondaryPreferred
    - nearest
    - **Time**: 2-3 hours
    - **Use Case**: Scale reads with secondaries

14. **Exercise 14: Write Concerns**
    - w:1 (default), w:"majority"
    - Acknowledgment levels
    - Durability vs performance
    - Journal writes
    - **Time**: 2-3 hours
    - **Key Skill**: Understand consistency trade-offs

15. **Exercise 15: Backup & Restore**
    - mongodump and mongorestore
    - Point-in-time recovery
    - Replica set backup strategies
    - Continuous backup (MongoDB Atlas)
    - **Time**: 3-4 hours

### Checkpoint
- [ ] Replica set configured
- [ ] Understand failover mechanics
- [ ] Can tune read/write concerns
- [ ] Have backup strategy

**Total Time**: 14-19 hours

## Phase 4: Sharding & Scalability (Week 5-6)

### Goal
Scale MongoDB horizontally with sharding.

### Exercises
16. **Exercise 16: Sharding Concepts**
    - Shard key selection (MOST IMPORTANT!)
    - Chunk distribution
    - mongos (query router)
    - Config servers
    - **Time**: 4-5 hours
    - **Warning**: Shard key is permanent!

17. **Exercise 17: Sharded Cluster Setup**
    - 2 shards + mongos + config servers
    - Enable sharding on database
    - Shard collections
    - Monitor chunk distribution
    - **Time**: 5-6 hours
    - **Complex**: Most difficult MongoDB topic

18. **Exercise 18: Shard Key Strategies**
    - Hashed shard keys
    - Ranged shard keys
    - Compound shard keys
    - Avoid hotspots
    - **Time**: 4-5 hours
    - **Critical**: Bad shard key = performance disaster

19. **Exercise 19: Scaling Operations**
    - Add new shards
    - Remove shards
    - Balancer configuration
    - Zone sharding (geo-distribution)
    - **Time**: 3-4 hours

20. **Exercise 20: Sharded Cluster Monitoring**
    - sh.status()
    - Balancer status
    - Chunk distribution
    - Query routing performance
    - **Time**: 2-3 hours

### Checkpoint
- [ ] Understand sharding architecture
- [ ] Can choose appropriate shard keys
- [ ] Sharded cluster deployed
- [ ] Know scaling limitations

**Total Time**: 18-23 hours

## Phase 5: Application Development (Week 7)

### Goal
Integrate MongoDB with applications.

### Exercises
21. **Exercise 21: Python with PyMongo**
    - Connect to MongoDB
    - CRUD with Python
    - Aggregation pipelines
    - Error handling
    - Connection pooling
    - **Time**: 4-5 hours
    - **Integration**: Build Kafka consumer that writes to MongoDB!

22. **Exercise 22: Node.js with Mongoose**
    - Define schemas with Mongoose
    - Models and validation
    - Middleware (pre/post hooks)
    - Population (joins)
    - **Time**: 4-5 hours

23. **Exercise 23: Transactions** ⭐ NEW IN MONGODB 4.0+
    - Multi-document ACID transactions
    - startSession, commitTransaction
    - Rollback on error
    - Performance implications
    - **Time**: 3-4 hours
    - **Use Case**: E-commerce orders

24. **Exercise 24: Change Streams**
    - Watch collection changes
    - Resume tokens
    - Integration with Kafka
    - Real-time notifications
    - **Time**: 4-5 hours
    - **Powerful**: Like CDC for MongoDB!

25. **Exercise 25: Connection Pooling**
    - Pool size configuration
    - Connection lifecycle
    - Monitoring pool usage
    - Best practices
    - **Time**: 2-3 hours

### Checkpoint
- [ ] Can build applications with MongoDB
- [ ] Understand transactions
- [ ] Know change streams
- [ ] Proper connection handling

**Total Time**: 17-22 hours

## Phase 6: Security & Operations (Week 8)

### Goal
Secure MongoDB for production.

### Exercises
26. **Exercise 26: Authentication & Authorization**
    - Enable authentication
    - Create users with roles
    - Built-in roles (read, readWrite, dbAdmin)
    - Custom roles
    - **Time**: 3-4 hours
    - **Critical**: Never run MongoDB without auth!

27. **Exercise 27: Encryption**
    - Encryption at rest
    - TLS/SSL for wire encryption
    - Field-level encryption
    - Key management
    - **Time**: 3-4 hours

28. **Exercise 28: Auditing**
    - Enable audit logging
    - Track access patterns
    - Compliance requirements
    - Log analysis
    - **Time**: 2-3 hours

29. **Exercise 29: Production Best Practices**
    - Separate data and journal drives
    - WiredTiger cache sizing
    - Read concern levels
    - Monitoring with MongoDB Cloud Manager
    - **Time**: 4-5 hours

30. **Exercise 30: Disaster Recovery**
    - Backup strategies
    - Restore procedures
    - Multi-region setup
    - Recovery time objectives (RTO)
    - **Time**: 3-4 hours

### Checkpoint
- [ ] MongoDB secured with authentication
- [ ] Encryption enabled
- [ ] Production best practices applied
- [ ] DR plan documented

**Total Time**: 15-20 hours

## Phase 7: Advanced Patterns (Week 9)

### Goal
Master MongoDB design patterns.

### Exercises
31. **Exercise 31: Schema Design Patterns** ⭐ ADVANCED
    - Attribute pattern
    - Bucket pattern (time-series)
    - Computed pattern (caching)
    - Extended reference pattern
    - Subset pattern
    - **Time**: 6-8 hours
    - **Resource**: MongoDB schema design patterns blog

32. **Exercise 32: Time-Series Collections**
    - Time-series optimizations (MongoDB 5.0+)
    - Granularity settings
    - Automatic bucketing
    - Expiration policies
    - **Time**: 4-5 hours
    - **Use Case**: IoT data, metrics

33. **Exercise 33: Full-Text Search**
    - Text indexes
    - $text operator
    - Search Atlas (managed Elasticsearch)
    - Scoring and relevance
    - **Time**: 3-4 hours

34. **Exercise 34: Geospatial Queries**
    - 2d and 2dsphere indexes
    - $near, $geoWithin
    - $geoNear aggregation
    - **Use Case**: Find stores near user
    - **Time**: 3-4 hours

35. **Exercise 35: Large Documents**
    - GridFS for files >16MB
    - Store files in MongoDB
    - Stream files
    - Use cases and alternatives (S3 often better)
    - **Time**: 2-3 hours

### Checkpoint
- [ ] Know 5+ schema design patterns
- [ ] Can optimize for time-series
- [ ] Understand geospatial queries
- [ ] Know GridFS limitations

**Total Time**: 18-24 hours

## Phase 8: MongoDB on Kubernetes (Week 10)

### Goal
Deploy MongoDB on Kubernetes.

### Exercises
36. **Exercise 36: StatefulSets for MongoDB**
    - Deploy single-node MongoDB
    - Persistent volumes
    - Headless service
    - Init containers
    - **Time**: 4-5 hours
    - **Integration**: Use your K8s knowledge!

37. **Exercise 37: MongoDB Operator**
    - Install MongoDB Community Operator
    - Deploy replica set with CRDs
    - Manage with kubectl
    - Automatic failover
    - **Time**: 5-6 hours
    - **Recommended**: Easier than StatefulSets

38. **Exercise 38: Backup on Kubernetes**
    - PVC snapshots
    - CronJob for mongodump
    - Velero integration
    - Restore procedures
    - **Time**: 4-5 hours

39. **Exercise 39: Monitoring MongoDB on K8s**
    - Prometheus + MongoDB Exporter
    - Grafana dashboards
    - Alerting rules
    - Performance metrics
    - **Time**: 4-5 hours
    - **Integration**: Prometheus/Grafana path!

40. **Exercise 40: Secrets Management**
    - Kubernetes Secrets
    - External Secrets Operator
    - Connection strings in ConfigMap
    - Rotate credentials
    - **Time**: 2-3 hours

### Checkpoint
- [ ] MongoDB running on Kubernetes
- [ ] Replica set automated
- [ ] Backup strategy implemented
- [ ] Monitoring in place

**Total Time**: 19-24 hours

## Phase 9: Integration & Complete Project (Week 11-12)

### Goal
Build complete application integrating multiple technologies.

### Project: Real-Time E-Commerce Platform

**Architecture**:
```
Kafka (orders) → Python Consumer → MongoDB (catalog, orders)
                                    ↓
                              ClickHouse (analytics)
```

**Components**:
1. **Product Catalog in MongoDB** (8-10 hours)
   - Products collection (embed reviews)
   - Categories (reference pattern)
   - Inventory tracking
   - Search with text indexes
   - Geospatial store locator

2. **Order Processing** (8-10 hours)
   - Kafka producer (orders)
   - MongoDB consumer (store orders)
   - Transactions for inventory
   - Change streams to ClickHouse

3. **User Profiles** (6-8 hours)
   - User collection
   - Shopping cart (embedded)
   - Order history (extended reference)
   - Personalization data

4. **Analytics Pipeline** (6-8 hours)
   - Change streams from MongoDB
   - Stream to Kafka
   - Load into ClickHouse
   - Real-time dashboards

5. **Deployment & Operations** (8-10 hours)
   - MongoDB replica set on K8s
   - Kafka on K8s (you have this!)
   - CI/CD pipeline
   - Monitoring dashboards
   - Documentation

### Checkpoint
- [ ] Complete e-commerce platform
- [ ] MongoDB + Kafka + ClickHouse integrated
- [ ] Handles 1000s requests/sec
- [ ] Production-ready deployment
- [ ] Full documentation

**Total Time**: 36-46 hours

## Total Learning Time

| Phase | Hours | Weeks | Key Focus |
|-------|-------|-------|-----------|
| Prerequisites | 1-2 | 0.5 | Setup |
| Phase 1: Fundamentals | 14-19 | 2 | CRUD, Modeling |
| Phase 2: Performance | 16-21 | 1 | Indexes, Aggregation |
| Phase 3: Replication | 14-19 | 1 | High Availability |
| Phase 4: Sharding | 18-23 | 2 | Horizontal Scaling |
| Phase 5: Application Dev | 17-22 | 1 | Python, Node.js |
| Phase 6: Security | 15-20 | 1 | Production Security |
| Phase 7: Advanced | 18-24 | 1 | Design Patterns |
| Phase 8: Kubernetes | 19-24 | 1 | K8s Deployment |
| Phase 9: Project | 36-46 | 2 | Complete System |
| **Total** | **168-220** | **12-14** | **MongoDB Mastery** |

## Integration with Other Paths

### Kafka
- Store Kafka messages in MongoDB
- Change streams → Kafka topics
- Event sourcing patterns

### ClickHouse
- OLTP in MongoDB, OLAP in ClickHouse
- CDC pipeline: MongoDB → Kafka → ClickHouse
- Best of both worlds!

### Kubernetes
- Deploy MongoDB with operators
- StatefulSets for replica sets
- Persistent storage

### PostgreSQL Comparison
- Use both! Different strengths
- PostgreSQL for structured, transactional
- MongoDB for flexible, catalog-like data

## MongoDB Atlas (Managed Service)

### Free Tier (Perfect for Learning!)
- 512 MB storage (forever free)
- Shared clusters
- All features available
- No credit card required

### When to use Atlas vs Self-Hosted?
**Use Atlas**:
- Starting out (easiest)
- Small-medium applications
- Don't want to manage operations
- Want automatic backups, monitoring

**Use Self-Hosted**:
- Large scale (cost optimization)
- Strict data residency requirements
- Full control needed
- Learning operations

## Common Mistakes to Avoid

### ❌ Don't
1. Treat MongoDB like SQL (no joins mindset)
2. Choose bad shard keys (can't change!)
3. Embed huge arrays (16MB doc limit)
4. Ignore indexes (slow queries!)
5. Run without authentication (security risk!)
6. Over-normalize (this isn't SQL)
7. Use MongoDB for everything (know limitations)

### ✅ Do
1. Embrace document model (embed when makes sense)
2. Plan shard keys carefully (consult before adding)
3. Use references for large, independent data
4. Index frequently queried fields
5. Enable authentication from day 1
6. Denormalize for read performance
7. Use right tool for job (PostgreSQL for complex joins)

## Resources

### Official Documentation
- **MongoDB Manual** - docs.mongodb.com (excellent docs!)
- **MongoDB University** - learn.mongodb.com (FREE courses!)
- **Schema Design Patterns** - mongodb.com/blog (must-read!)

### Books ⭐
- **"MongoDB: The Definitive Guide"** by Shannon Bradshaw
- **"MongoDB Applied Design Patterns"**
- **"50 Tips and Tricks for MongoDB Developers"**

### Courses
- **MongoDB University** (M001, M121, M201) - FREE!
- **MongoDB for Python Developers** - FREE on MongoDB University
- **MongoDB Performance** (M201) - FREE

### Blogs
- **MongoDB Blog** - engineering.mongodb.com
- **Percona MongoDB Blog**

### Certifications
- **MongoDB Certified Developer Associate** 
- **MongoDB Certified DBA Associate**

## Success Metrics

You've mastered MongoDB when:

✅ Can model data for MongoDB (not SQL-style!)  
✅ Choose embed vs reference appropriately  
✅ Create optimal indexes for queries  
✅ Write complex aggregation pipelines  
✅ Set up replica sets and sharding  
✅ Know when to use MongoDB vs PostgreSQL  
✅ Can integrate with Kafka and ClickHouse  
✅ Understand mongoDB limitations and work around them  

## You've Got This! 🍃

MongoDB's flexible schema makes it fun to work with. Coming from Kafka, you'll love how naturally MongoDB works with event-driven architectures!

**Start with Phase 1, take the free MongoDB University courses, and you'll be modeling documents like a pro in 3-4 months!** 📄✨
