# Section 01 — Introduction to DynamoDB

> 🎯 **Goal:** Understand what DynamoDB is, where it fits, and when to use it — before writing a single line of code.

---

## Table of Contents

1. [What is DynamoDB?](#1-what-is-dynamodb)
2. [DynamoDB vs Traditional SQL Databases](#2-dynamodb-vs-traditional-sql-databases)
3. [DynamoDB vs Other NoSQL Databases](#3-dynamodb-vs-other-nosql-databases)
4. [Real-World Use Cases](#4-real-world-use-cases)
5. [DynamoDB Pricing Overview](#5-dynamodb-pricing-overview)
6. [Hands-On: Create Your First Table](#6-hands-on-create-your-first-table)

---

## 1. What is DynamoDB?

Amazon DynamoDB is a **fully managed, serverless NoSQL database** provided by AWS.

### Key Characteristics

| Feature | Details |
|---|---|
| Type | Key-Value + Document Store |
| Managed By | AWS (no servers to provision or patch) |
| Scaling | Horizontal, automatic |
| Availability | Multi-AZ by default (99.999% SLA) |
| Latency | Single-digit millisecond reads/writes |
| Data Model | Flexible, schema-less items |

### What "Fully Managed" Actually Means

You do **NOT** have to worry about:
- Provisioning servers
- OS patching
- Database software upgrades
- Replication setup
- Failover configuration

AWS handles all of it. You just create a table and start reading/writing.

### The DynamoDB Promise

> *"DynamoDB scales to handle more than 10 trillion requests per day and can support peaks of more than 20 million requests per second."* — AWS

Amazon.com itself uses DynamoDB for Prime Day, Black Friday, and its shopping cart — one of the highest-traffic workloads on earth.

---

## 2. DynamoDB vs Traditional SQL Databases

Understanding the differences will help you know **when DynamoDB is the right tool** and when it isn't.

### Side-by-Side Comparison

| Concept | SQL (e.g., PostgreSQL) | DynamoDB |
|---|---|---|
| Schema | Fixed, defined upfront | Flexible, per-item |
| Relationships | Foreign keys, JOINs | No native JOINs |
| Query Language | SQL | PartiQL / API calls |
| Scaling | Vertical (bigger server) | Horizontal (more partitions) |
| Transactions | Full ACID | Limited ACID (TransactWrite) |
| Indexing | Any column | Only defined indexes (GSI/LSI) |
| Best For | Complex queries, reporting | High-speed, predictable access |

### Schema Difference — A Visual Example

**SQL Table (rigid schema):**
```sql
CREATE TABLE users (
    id         INT PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    email      VARCHAR(100) NOT NULL,
    age        INT
);
```
Every row must follow this exact structure. You can't add a field for one user only.

**DynamoDB Table (flexible schema):**
```json
// User 1 — basic
{ "PK": "USER#1", "name": "Alice", "email": "alice@example.com" }

// User 2 — has extra fields (perfectly valid!)
{ "PK": "USER#2", "name": "Bob", "email": "bob@example.com", "age": 30, "preferences": { "theme": "dark" } }

// User 3 — completely different shape (also valid!)
{ "PK": "USER#3", "name": "Charlie", "socialLogin": "google", "lastSeen": "2024-01-15" }
```

> ⚠️ **Teaching Point:** This flexibility is powerful but dangerous if you don't plan your data model carefully. We'll cover Data Modeling in Section 07.

### The JOINs Problem

SQL makes it easy to query across tables:
```sql
-- SQL: get a user and their orders
SELECT users.name, orders.total
FROM users
JOIN orders ON users.id = orders.user_id
WHERE users.id = 42;
```

DynamoDB has **no JOINs**. You solve this in two ways:
1. **Denormalize** — store related data together in one item
2. **Single-Table Design** — store multiple entity types in one table (covered in Section 07)

### When to Choose SQL over DynamoDB

- You need complex ad-hoc queries (reporting, analytics)
- You have many-to-many relationships that change frequently
- Your team is more comfortable with SQL
- Your data access patterns are unpredictable

### When to Choose DynamoDB over SQL

- You need massive scale (millions of requests/second)
- Your access patterns are well-defined and consistent
- You need single-digit millisecond latency
- You want zero operational overhead

---

## 3. DynamoDB vs Other NoSQL Databases

Not all NoSQL databases are the same. Here's how DynamoDB compares to popular alternatives.

### Comparison Table

| Feature | DynamoDB | MongoDB | Cassandra | Redis |
|---|---|---|---|---|
| Type | Key-Value + Document | Document | Wide-Column | In-Memory Key-Value |
| Hosting | AWS Managed only | Self-host or Atlas | Self-host or Astra | Self-host or ElastiCache |
| Query Flexibility | Low–Medium | High | Medium | Low |
| Latency | Single-digit ms | Low ms | Low ms | Sub-ms |
| Scale | Automatic | Manual sharding | Manual tuning | Limited by RAM |
| Cost Model | Pay per request | Compute-based | Compute-based | Compute-based |
| Best For | AWS-native, scale | Flexible queries | Time-series, logs | Caching, sessions |

### DynamoDB vs MongoDB

```
MongoDB Strengths:
  ✅ Rich query language ($match, $group, $lookup)
  ✅ Easier to get started with flexible queries
  ✅ Can run anywhere (not locked into AWS)

DynamoDB Strengths:
  ✅ Zero ops — fully serverless
  ✅ Automatic scaling without configuration
  ✅ Deep AWS integration (Lambda, IAM, Streams → EventBridge)
  ✅ Predictable performance at any scale
```

### DynamoDB vs Redis

```
Redis is a cache. DynamoDB is a database.

Use Redis WHEN:
  - You need sub-millisecond latency (leaderboards, rate limiting)
  - Data fits in memory
  - You're okay with potential data loss (volatile)

Use DynamoDB WHEN:
  - You need durability (data must not be lost)
  - Dataset is too large for memory
  - You need complex access patterns
```

> 💡 **Real Pattern:** Use **both** together — DynamoDB as the source of truth, Redis (or DAX) as a caching layer in front of it.

---

## 4. Real-World Use Cases

### Use Case 1: E-Commerce Shopping Cart

**Why DynamoDB?**
- Millions of concurrent users adding/removing items
- Each user's cart is isolated (access by user ID)
- Needs to survive massive traffic spikes (Prime Day)
- TTL to auto-expire abandoned carts

```json
// Cart item in DynamoDB
{
  "PK": "CART#user_123",
  "SK": "ITEM#product_456",
  "productName": "Mechanical Keyboard",
  "quantity": 2,
  "price": 89.99,
  "addedAt": "2024-01-15T10:30:00Z",
  "ttl": 1705449000   // auto-expires after 7 days of inactivity
}
```

---

### Use Case 2: Gaming Leaderboard

**Why DynamoDB?**
- Real-time score updates from thousands of players simultaneously
- Need to query "top 100 players" instantly
- Scores change constantly

```json
// Leaderboard entry
{
  "PK": "LEADERBOARD#global",
  "SK": "SCORE#000099850#player_789",  // zero-padded for sort order
  "playerName": "xXDragonSlayerXx",
  "score": 99850,
  "level": 47,
  "timestamp": "2024-01-15T22:15:00Z"
}
```

---

### Use Case 3: IoT Device Data

**Why DynamoDB?**
- Millions of devices sending sensor readings every second
- Time-series access (get last N readings for a device)
- TTL to auto-delete old readings

```json
// IoT sensor reading
{
  "PK": "DEVICE#sensor_001",
  "SK": "2024-01-15T10:30:00Z",
  "temperature": 22.5,
  "humidity": 60,
  "batteryLevel": 87,
  "ttl": 1707955800  // delete after 30 days
}
```

---

### Use Case 4: User Session Store

**Why DynamoDB?**
- Sessions need fast reads on every API request
- Sessions expire naturally (TTL feature)
- Scales with user traffic automatically

```json
// Session token
{
  "PK": "SESSION#abc123xyz",
  "userId": "user_456",
  "createdAt": "2024-01-15T09:00:00Z",
  "ipAddress": "192.168.1.1",
  "ttl": 1705450800  // auto-expires in 24 hours
}
```

---

### Use Case 5: Ad Tech Click Tracking

**Why DynamoDB?**
- Billions of click events per day
- Need to track clicks per ad per user
- High write throughput required

```json
// Ad click event
{
  "PK": "AD#campaign_789",
  "SK": "CLICK#2024-01-15T10:30:00.123Z#user_123",
  "adId": "campaign_789",
  "userId": "user_123",
  "deviceType": "mobile",
  "country": "US"
}
```

---

### Use Case Matrix

| Scenario | DynamoDB? | Why |
|---|---|---|
| User profiles | ✅ Yes | Simple key-based lookup |
| Shopping cart | ✅ Yes | Per-user isolation, scale |
| Session store | ✅ Yes | TTL + fast reads |
| Gaming leaderboard | ✅ Yes | Sort key tricks |
| IoT time-series | ✅ Yes | High write throughput |
| Financial reporting | ❌ No | Needs complex aggregations |
| Product catalog search | ⚠️ Maybe | Use with OpenSearch for search |
| Social feed (complex graph) | ⚠️ Maybe | Requires careful modeling |
| Analytics / BI queries | ❌ No | Use Redshift or Athena instead |

---

## 5. DynamoDB Pricing Overview

### Two Capacity Modes

#### Option A: On-Demand Mode

You pay **per request**. No capacity planning needed.

| Operation | Price (us-east-1) |
|---|---|
| Write Request Unit (WRU) | $1.25 per million |
| Read Request Unit (RRU) | $0.25 per million |
| Storage | $0.25 per GB/month |

**Best for:**
- New applications with unpredictable traffic
- Dev/test environments
- Spiky or infrequent workloads

#### Option B: Provisioned Mode

You reserve **Read Capacity Units (RCUs)** and **Write Capacity Units (WCUs)** per hour.

| Unit | Price (us-east-1) |
|---|---|
| WCU (1 write/sec) | $0.00065 per hour |
| RCU (1 read/sec) | $0.00013 per hour |
| Storage | $0.25 per GB/month |

**Best for:**
- Predictable, consistent traffic
- Cost optimization at scale
- Can enable Auto Scaling to adjust automatically

#### Cost Comparison Example

> Scenario: 1 million reads + 100K writes per day

```
On-Demand:
  Reads:  1,000,000 × $0.25/million  = $0.25/day
  Writes: 100,000   × $1.25/million  = $0.125/day
  Total:  ~$0.375/day → ~$11.25/month

Provisioned (steady traffic ~12 reads/sec, 1.2 writes/sec):
  RCU: 12 × $0.00013 × 730hrs   = $1.14/month
  WCU: 2  × $0.00065 × 730hrs   = $0.95/month
  Total:  ~$2.09/month
```

> 💡 Provisioned is ~5x cheaper at steady load. On-Demand is better for unpredictable traffic.

### Free Tier (Always Free)

AWS DynamoDB has a **permanent free tier** (not just 12 months):

| Resource | Free Amount |
|---|---|
| Storage | 25 GB |
| Read Capacity | 25 RCUs |
| Write Capacity | 25 WCUs |
| DynamoDB Streams | 2.5 million read requests |

> ✅ **The free tier is enough to run small production apps at zero cost.**

### Hidden Costs to Watch Out For

```
1. Global Tables          → 2x the write cost (replicated writes)
2. DAX (caching layer)    → EC2 instance costs, not per-request
3. DynamoDB Streams       → charged per read request on stream
4. Data Transfer Out      → standard AWS data transfer rates apply
5. On-Demand switchover   → can only switch modes once every 24 hours
```

---

## 6. Hands-On: Create Your First Table

### Option A: AWS Console (UI)

1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Fill in:
   - **Table name:** `Users`
   - **Partition key:** `PK` (String)
   - **Sort key:** `SK` (String) ← optional but recommended
4. Leave **"Default settings"** selected for now
5. Click **"Create table"**

---

### Option B: AWS SDK (Python / boto3)

```bash
pip install boto3
```

```python
import boto3
from datetime import datetime

# Create client
dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("Users")

# Write an item
def create_user(user_id, name, email):
    table.put_item(
        Item={
            "PK": f"USER#{user_id}",
            "SK": "PROFILE",
            "name": name,
            "email": email,
            "createdAt": datetime.utcnow().isoformat(),
        }
    )
    print(f"✅ User {user_id} created")

# Read an item
def get_user(user_id):
    response = table.get_item(
        Key={
            "PK": f"USER#{user_id}",
            "SK": "PROFILE",
        }
    )
    item = response.get("Item")
    if not item:
        print("❌ User not found")
        return None
    print(f"✅ Found user: {item}")
    return item

# Run it
create_user("1", "Alice", "alice@example.com")
create_user("2", "Bob",   "bob@example.com")
get_user("1")
```

---

## Section Summary

| Topic | Key Takeaway |
|---|---|
| What is DynamoDB | Fully managed, serverless NoSQL by AWS — no ops burden |
| vs SQL | Schema-less, no JOINs, horizontal scale — design for access patterns |
| vs NoSQL | Best when you're on AWS and need automatic scale + zero ops |
| Use Cases | E-commerce, gaming, IoT, sessions, ad tech |
| Pricing | Free tier covers small production apps; on-demand for variable traffic |
| First Table | CLI / SDK / Console — all three are valid entry points |

---

*YouTube Reference · DynamoDB Series · Section 01 of 08*

---
---

# Section 02 — Core Concepts & Data Model

> 🎯 **Goal:** Deeply understand how DynamoDB structures data — tables, items, keys, and capacity. Get this right and everything else becomes easy.

---

## Table of Contents

1. [Tables, Items & Attributes](#1-tables-items--attributes)
2. [Primary Keys — Partition Key & Sort Key](#2-primary-keys--partition-key--sort-key)
3. [How DynamoDB Stores Data Internally](#3-how-dynamodb-stores-data-internally)
4. [Read/Write Capacity Units — RCU & WCU](#4-readwrite-capacity-units--rcu--wcu)
5. [On-Demand vs Provisioned Capacity](#5-on-demand-vs-provisioned-capacity)
6. [Item Size Limits & Best Practices](#6-item-size-limits--best-practices)
7. [Hands-On: Explore the Data Model](#7-hands-on-explore-the-data-model)

---

## 1. Tables, Items & Attributes

### The Three Layers of DynamoDB Data

```
┌─────────────────────────────────────────┐
│               TABLE                     │  ← like a database table, but schema-less
│  ┌───────────────────────────────────┐  │
│  │              ITEM                 │  │  ← like a row, but flexible shape
│  │  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ATTRIBUTE │  │  ATTRIBUTE   │  │  │  ← like columns, but per-item
│  │  │ PK: "U1" │  │ name: "Bob"  │  │  │
│  │  └──────────┘  └──────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### Tables

- A **Table** is the top-level container in DynamoDB
- One AWS account can have **unlimited tables** per region
- Each table is **independent** — no foreign key relationships between tables
- Table names must be **unique within an AWS account + region**

### Items

- An **Item** is a single record inside a table (equivalent to a "row" in SQL)
- Each item is uniquely identified by its **primary key**
- Items in the same table can have **completely different attributes** — no fixed schema
- Maximum item size: **400 KB**

### Attributes

An **Attribute** is a name-value pair stored on an item. DynamoDB supports these data types:

| Category | Type | Symbol | Example |
|---|---|---|---|
| Scalar | String | S | `"hello"` |
| Scalar | Number | N | `42`, `3.14` |
| Scalar | Binary | B | binary blob |
| Scalar | Boolean | BOOL | `true` / `false` |
| Scalar | Null | NULL | `null` |
| Set | String Set | SS | `["a", "b", "c"]` |
| Set | Number Set | NS | `[1, 2, 3]` |
| Set | Binary Set | BS | set of blobs |
| Document | List | L | `[1, "two", true]` (mixed types) |
| Document | Map | M | `{"city": "NYC", "zip": "10001"}` |

> ⚠️ **Teaching Point:** Sets (SS, NS, BS) do NOT allow duplicates and have NO ordering. Lists (L) allow duplicates and maintain order.

### SQL vs DynamoDB — Terminology Map

| SQL | DynamoDB |
|---|---|
| Table | Table |
| Row | Item |
| Column | Attribute |
| Primary Key | Partition Key (+ Sort Key) |
| Index | GSI / LSI |
| NULL column | Attribute simply absent |

---

## 2. Primary Keys — Partition Key & Sort Key

The primary key is the **most important design decision** in DynamoDB. You cannot change it after table creation.

### Type 1: Simple Primary Key (Partition Key only)

Just one attribute uniquely identifies each item.

```
Table: Countries

┌──────────────────┬────────────────┬──────────┐
│ PK (countryCode) │ name           │ capital  │
├──────────────────┼────────────────┼──────────┤
│ US               │ United States  │ DC       │
│ IN               │ India          │ New Delhi│
│ DE               │ Germany        │ Berlin   │
└──────────────────┴────────────────┴──────────┘
```

**Rule:** Every item must have a unique `countryCode`. No two items can share the same PK.

**Use when:** Each entity is accessed by a single, unique identifier (e.g., config tables, lookup tables).

### Type 2: Composite Primary Key (Partition Key + Sort Key)

Two attributes together uniquely identify each item.

```
Table: Orders

┌──────────────┬──────────────────────┬─────────┬────────┐
│ PK (userId)  │ SK (orderId)         │ total   │ status │
├──────────────┼──────────────────────┼─────────┼────────┤
│ USER#1       │ ORDER#2024-01-15#001 │ 59.99   │ PAID   │
│ USER#1       │ ORDER#2024-01-16#002 │ 120.00  │ SHIPPED│
│ USER#1       │ ORDER#2024-01-17#003 │ 9.99    │ PENDING│
│ USER#2       │ ORDER#2024-01-15#004 │ 250.00  │ PAID   │
└──────────────┴──────────────────────┴─────────┴────────┘
```

**Rule:** The combination of PK + SK must be unique. Same PK is fine — it groups items together.

**Power:** You can now **query** — "give me all orders for USER#1" or "give me orders for USER#1 between Jan 15 and Jan 17".

**Use when:** You have a one-to-many relationship (one user → many orders, one device → many readings).

### Choosing Good Key Names

> 💡 **Best Practice:** Use generic names `PK` and `SK` instead of specific names like `userId` and `orderId`.

```
❌ Specific names (inflexible):
   Partition Key: userId
   Sort Key: orderId
   → Your table can only hold Users and Orders

✅ Generic names (flexible):
   Partition Key: PK
   Sort Key: SK
   → Your table can hold ANY entity type (single-table design)
```

### Key Design Rules

```
✅ Partition key MUST be present on every item
✅ Sort key MUST be present on every item (if table has one)
✅ PK + SK combination must be globally unique
❌ You CANNOT update a primary key — delete and re-insert
❌ You CANNOT add/remove a sort key after table creation
```

---

## 3. How DynamoDB Stores Data Internally

Understanding this prevents the most common DynamoDB performance mistake: **hot partitions**.

### Partitioning

DynamoDB splits your data across multiple **partitions** (physical storage nodes behind the scenes).

```
Your Table
    │
    ├── Partition A  →  stores items where hash(PK) falls in range A
    ├── Partition B  →  stores items where hash(PK) falls in range B
    └── Partition C  →  stores items where hash(PK) falls in range C
```

- DynamoDB uses a **hash function** on your Partition Key to decide which partition an item lives on
- All items with the **same Partition Key** always live on the **same partition**
- Items are **sorted by Sort Key** within each partition

### Why This Matters — The Hot Partition Problem

```
❌ BAD Partition Key — all traffic hits ONE partition:

   PK = "US"  →  all American users write to the same partition
   PK = "2024-01-15"  →  all today's events hit one partition
   PK = "STATUS#ACTIVE"  →  millions of active users on one node

✅ GOOD Partition Key — traffic spreads across many partitions:

   PK = "USER#<uuid>"  →  each user goes to a different partition
   PK = "DEVICE#<deviceId>"  →  each device spreads the load
   PK = "ORDER#<orderId>"  →  random distribution
```

> ⚠️ **Teaching Point:** A hot partition causes throttling even if you have plenty of overall capacity. The goal is **even distribution** of reads and writes.

### Sort Key Ordering

Within a partition, items are stored **sorted lexicographically** by Sort Key:

```
PK = "USER#1"

SK = "ORDER#2024-01-01"   ← stored first
SK = "ORDER#2024-01-15"
SK = "ORDER#2024-01-20"
SK = "PROFILE"            ← stored last (P > O in alphabet)
```

This is why Sort Key design is so powerful — you can query ranges efficiently:
- "Get all orders between Jan 01 and Jan 20"
- "Get everything starting with ORDER#"

---

## 4. Read/Write Capacity Units — RCU & WCU

### Write Capacity Unit (WCU)

**1 WCU = 1 write of up to 1 KB per second**

```
Item size = 0.5 KB  →  1 WCU per write
Item size = 1 KB    →  1 WCU per write
Item size = 1.5 KB  →  2 WCUs per write  (always rounds UP)
Item size = 3 KB    →  3 WCUs per write
```

**Example calculation:**
```
You write 100 items/second, each 2.5 KB:
  WCUs needed = 100 writes × 3 WCUs (ceil of 2.5) = 300 WCUs
```

### Read Capacity Unit (RCU)

**1 RCU = 1 strongly consistent read of up to 4 KB per second**
**0.5 RCU = 1 eventually consistent read of up to 4 KB per second**

```
Strongly Consistent Read:
  Item size = 2 KB   →  1 RCU
  Item size = 4 KB   →  1 RCU
  Item size = 4.1 KB →  2 RCUs (rounds UP to next 4KB block)
  Item size = 8 KB   →  2 RCUs

Eventually Consistent Read (default):
  Item size = 4 KB   →  0.5 RCU
  Item size = 8 KB   →  1 RCU
```

### Strongly Consistent vs Eventually Consistent

| | Strongly Consistent | Eventually Consistent |
|---|---|---|
| Cost | 1 RCU per 4KB | 0.5 RCU per 4KB |
| Freshness | Always latest data | May be up to ~1 second stale |
| Use When | Banking, inventory, bookings | Social feeds, analytics, caches |
| Default? | ❌ No | ✅ Yes |

```python
# Eventually consistent (default) — cheaper
response = table.get_item(
    Key={"PK": "USER#1", "SK": "PROFILE"}
)

# Strongly consistent — use when you MUST have latest data
response = table.get_item(
    Key={"PK": "USER#1", "SK": "PROFILE"},
    ConsistentRead=True   # ← this doubles the RCU cost
)
```

### Capacity Unit Quick Reference

```
Operation            Size        Cost
─────────────────────────────────────────────────────
PutItem (write)      1 KB        1 WCU
PutItem (write)      2.5 KB      3 WCUs
GetItem (strong)     4 KB        1 RCU
GetItem (eventual)   4 KB        0.5 RCU
GetItem (strong)     9 KB        3 RCUs  (ceil(9/4) = 3)
UpdateItem           2 KB        2 WCUs
DeleteItem           any size    1 WCU minimum
```

> 💡 **Teaching Point:** Queries and Scans consume RCUs based on the **total bytes scanned**, not just the items returned. A filter expression doesn't save you RCUs — it filters AFTER the read.

---

## 5. On-Demand vs Provisioned Capacity

### On-Demand Mode

- Pay per **actual request** — no pre-planning
- DynamoDB automatically handles any traffic spike
- Ideal when traffic is **unpredictable or new**

```
Cost: ~$1.25 per million writes, ~$0.25 per million reads
```

### Provisioned Mode

- You declare **how many RCUs and WCUs per second** you need
- DynamoDB reserves that capacity for your table
- **Auto Scaling** can adjust capacity automatically based on usage

```
Cost: ~$0.00065/hr per WCU, ~$0.00013/hr per RCU
```

### Switching Between Modes

```
✅ You can switch between On-Demand and Provisioned
⚠️ You can only switch ONCE every 24 hours
```

### Auto Scaling (Provisioned Mode)

When using Provisioned mode, enable Auto Scaling so DynamoDB adjusts capacity automatically:

```
Set target utilization: 70%
Min capacity: 5 RCUs
Max capacity: 1000 RCUs

→ DynamoDB scales up when utilization > 70%
→ DynamoDB scales down when utilization drops
```

> ⚠️ **Teaching Point:** Auto Scaling reacts to traffic changes with a ~2 minute delay. It won't protect you from an **instant** traffic spike — for that, use On-Demand mode.

### Decision Guide

```
Use ON-DEMAND when:
  ✅ You don't know your traffic pattern yet
  ✅ Traffic is very spiky (flash sales, viral content)
  ✅ Dev/test tables (pay only when you test)
  ✅ Low-traffic tables (cheaper than provisioned minimums)

Use PROVISIONED when:
  ✅ Traffic is stable and predictable
  ✅ You want to cap your costs with reserved capacity
  ✅ You're running at high scale (provisioned = cheaper)
  ✅ You want Auto Scaling to handle gradual growth
```

---

## 6. Item Size Limits & Best Practices

### The 400 KB Limit

Every item in DynamoDB has a hard **400 KB maximum size**. This includes:
- All attribute names (counted in the size!)
- All attribute values
- The primary key

```
❌ What breaks the 400 KB limit:
   - Storing large blobs (images, PDFs, videos) directly in items
   - Embedding huge nested lists/maps in a single item
   - Very long attribute names multiplied across many attributes

✅ What to do instead:
   - Store large files in S3, save only the S3 URL in DynamoDB
   - Break large items into multiple related items
   - Use short attribute names (saves space at scale)
```

### Attribute Name Size Tip

Attribute names count toward your item size AND your RCU/WCU cost:

```python
# ❌ Long names — wastes space in every item
{
    "userIdentifier": "USER#1",
    "emailAddress": "alice@example.com",
    "registrationTimestamp": "2024-01-15T10:00:00Z"
}

# ✅ Short names — especially important for high-volume tables
{
    "PK": "USER#1",
    "em": "alice@example.com",
    "ca": "2024-01-15T10:00:00Z"
}
```

> 💡 **Balance readability vs efficiency.** For dev/test tables, readable names are fine. For tables storing billions of items, short names add up to real cost savings.

### Chunking Large Data

If your data must exceed 400 KB, split it across multiple items:

```python
# Split a large document into chunks
def write_large_document(table, doc_id, content):
    CHUNK_SIZE = 300_000  # 300 KB per chunk (safe margin)
    chunks = [content[i:i+CHUNK_SIZE] for i in range(0, len(content), CHUNK_SIZE)]

    for idx, chunk in enumerate(chunks):
        table.put_item(Item={
            "PK": f"DOC#{doc_id}",
            "SK": f"CHUNK#{idx:04d}",
            "data": chunk,
            "totalChunks": len(chunks)
        })

# Reassemble chunks on read
def read_large_document(table, doc_id):
    response = table.query(
        KeyConditionExpression="PK = :pk AND begins_with(SK, :prefix)",
        ExpressionAttributeValues={
            ":pk": f"DOC#{doc_id}",
            ":prefix": "CHUNK#"
        }
    )
    return "".join(item["data"] for item in sorted(response["Items"], key=lambda x: x["SK"]))
```

---

## 7. Hands-On: Explore the Data Model

### Step 1 — Create the Table in AWS Console

1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Set:
   - **Table name:** `BookStore`
   - **Partition key:** `PK` → Type: String
   - **Sort key:** `SK` → Type: String
4. Under **"Table settings"** → select **"Customize settings"**
5. Under **"Read/write capacity settings"** → choose **"On-demand"**
6. Click **"Create table"** and wait ~30 seconds

### Step 2 — Insert Items with Different Shapes (Python)

```python
import boto3
from datetime import datetime

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("BookStore")

# Item Type 1: Author profile
table.put_item(Item={
    "PK": "AUTHOR#1",
    "SK": "PROFILE",
    "name": "George Orwell",
    "nationality": "British",
    "bornYear": 1903,
    "active": True
})

# Item Type 2: Book (notice — completely different attributes, same table!)
table.put_item(Item={
    "PK": "AUTHOR#1",
    "SK": "BOOK#animal-farm",
    "title": "Animal Farm",
    "publishedYear": 1945,
    "genre": "Political Satire",
    "priceUSD": 9.99,
    "tags": ["classic", "dystopia", "allegory"]   # String Set
})

# Item Type 3: Another book by same author
table.put_item(Item={
    "PK": "AUTHOR#1",
    "SK": "BOOK#1984",
    "title": "1984",
    "publishedYear": 1949,
    "genre": "Dystopian Fiction",
    "priceUSD": 11.99,
    "tags": ["classic", "dystopia", "surveillance"]
})

# Item Type 4: A review (nested Map attribute)
table.put_item(Item={
    "PK": "AUTHOR#1",
    "SK": "REVIEW#user_42#1984",
    "rating": 5,
    "comment": "One of the greatest books ever written.",
    "reviewer": {            # ← Map attribute (M type)
        "userId": "user_42",
        "name": "Alice",
        "country": "US"
    },
    "reviewedAt": datetime.utcnow().isoformat()
})

print("✅ All items inserted")
```

### Step 3 — Fetch Items and Observe the Structure (Python)

```python
# Get a single item by exact key
response = table.get_item(
    Key={"PK": "AUTHOR#1", "SK": "PROFILE"}
)
print("Author Profile:", response["Item"])

# Get a single book
response = table.get_item(
    Key={"PK": "AUTHOR#1", "SK": "BOOK#1984"}
)
print("Book:", response["Item"])

# Notice: same PK, totally different attribute shapes — no errors!
```

### Step 4 — Observe in the AWS Console

1. Go to your **BookStore** table in the DynamoDB console
2. Click **"Explore table items"**
3. Observe:
   - All 4 items share `PK = AUTHOR#1`
   - Each item has a completely different set of attributes
   - Items are sorted by `SK` alphabetically within the partition

### Step 5 — Calculate RCU/WCU for Your Items (Python)

```python
import sys
import json

def estimate_item_size_kb(item):
    """Rough estimate of DynamoDB item size in KB"""
    # Attribute names + values contribute to size
    serialized = json.dumps(item, default=str)
    size_bytes = len(serialized.encode("utf-8"))
    return size_bytes / 1024

def calculate_wcu(item):
    size_kb = estimate_item_size_kb(item)
    import math
    return math.ceil(size_kb)   # round up to nearest 1 KB

def calculate_rcu_strong(item):
    size_kb = estimate_item_size_kb(item)
    import math
    return math.ceil(size_kb / 4)   # round up to nearest 4 KB block

def calculate_rcu_eventual(item):
    return calculate_rcu_strong(item) * 0.5

# Test with our book item
book = {
    "PK": "AUTHOR#1",
    "SK": "BOOK#1984",
    "title": "1984",
    "publishedYear": 1949,
    "genre": "Dystopian Fiction",
    "priceUSD": 11.99,
    "tags": ["classic", "dystopia", "surveillance"]
}

print(f"Item size:               {estimate_item_size_kb(book):.3f} KB")
print(f"WCU cost per write:      {calculate_wcu(book)} WCU")
print(f"RCU cost (strong read):  {calculate_rcu_strong(book)} RCU")
print(f"RCU cost (eventual):     {calculate_rcu_eventual(book)} RCU")
```

Expected output:
```
Item size:               0.187 KB
WCU cost per write:      1 WCU
RCU cost (strong read):  1 RCU
RCU cost (eventual):     0.5 RCU
```

---

## Section Summary

| Concept | Key Takeaway |
|---|---|
| Tables, Items, Attributes | Table = container · Item = record · Attribute = field (flexible per item) |
| Partition Key | Mandatory · must be unique (simple key) or unique with SK (composite) |
| Sort Key | Optional but powerful · enables range queries · items sorted within partition |
| Partitioning | DynamoDB hashes PK to assign partitions · spread load evenly |
| Hot Partitions | Avoid low-cardinality PKs · aim for even distribution |
| WCU | 1 WCU = 1 write of 1 KB · round item size up to nearest KB |
| RCU | 1 RCU = 1 strong read of 4 KB · 0.5 RCU for eventual consistency |
| On-Demand | Pay per request · no planning · great for unpredictable traffic |
| Provisioned | Reserve capacity · cheaper at scale · use with Auto Scaling |
| 400 KB Limit | Max item size · store large files in S3 · keep attribute names short |

---

*YouTube Reference · DynamoDB Series · Section 02 of 08*

---
---

# Section 03 — CRUD Operations

> 🎯 **Goal:** Master every way to create, read, update, and delete items in DynamoDB — with live coding in AWS Console and Python.

---

## Table of Contents

1. [PutItem — Creating & Replacing Items](#1-putitem--creating--replacing-items)
2. [GetItem — Fetching a Single Item](#2-getitem--fetching-a-single-item)
3. [UpdateItem — Partial Updates](#3-updateitem--partial-updates)
4. [DeleteItem — Removing Items](#4-deleteitem--removing-items)
5. [BatchWriteItem & BatchGetItem](#5-batchwriteitem--batchgetitem)
6. [Condition Expressions](#6-condition-expressions)
7. [Hands-On: Full CRUD Workflow](#7-hands-on-full-crud-workflow)

---

## Setup — Table & Client Used in This Section

All examples use a `Products` table created with:
- **Partition Key:** `PK` (String)
- **Sort Key:** `SK` (String)
- **Capacity Mode:** On-Demand

**AWS Console Steps:**
1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Table name: `Products` · PK: `PK` (String) · SK: `SK` (String)
4. Settings → Customize → Capacity: **On-demand**
5. Click **"Create table"**

**Python client setup (reused in all examples below):**

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from datetime import datetime
import json

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("Products")
```

---

## 1. PutItem — Creating & Replacing Items

`PutItem` writes a **complete item** to the table. If an item with the same primary key already exists, **it gets completely overwritten**.

### Basic PutItem

```python
# Create a new product
table.put_item(
    Item={
        "PK": "PRODUCT#001",
        "SK": "DETAILS",
        "name": "Wireless Mouse",
        "brand": "Logitech",
        "priceUSD": 29.99,
        "stock": 150,
        "category": "Electronics",
        "createdAt": datetime.utcnow().isoformat(),
    }
)
print("✅ Product created")
```

### PutItem Overwrites Silently — Danger!

```python
# First write
table.put_item(Item={
    "PK": "PRODUCT#001", "SK": "DETAILS",
    "name": "Wireless Mouse", "priceUSD": 29.99, "stock": 150
})

# Second write — COMPLETELY replaces the first item
# The 'stock' field is now GONE — this is a silent data loss!
table.put_item(Item={
    "PK": "PRODUCT#001", "SK": "DETAILS",
    "name": "Wireless Mouse", "priceUSD": 34.99
    # ⚠️ 'stock' is missing — it will be deleted from the item!
})
```

> ⚠️ **Teaching Point:** `PutItem` replaces the ENTIRE item. If you only want to change one field, use `UpdateItem` instead.

### PutItem with Return Values

```python
# Get the OLD item back before it gets overwritten
response = table.put_item(
    Item={
        "PK": "PRODUCT#001", "SK": "DETAILS",
        "name": "Wireless Mouse", "priceUSD": 39.99, "stock": 120
    },
    ReturnValues="ALL_OLD"   # returns what was there before
)

if "Attributes" in response:
    print("Old item was:", response["Attributes"])
else:
    print("No previous item existed")
```

> 💡 `ReturnValues` options for PutItem: `"NONE"` (default) or `"ALL_OLD"`

---

## 2. GetItem — Fetching a Single Item

`GetItem` fetches **exactly one item** by its full primary key. It is the fastest, cheapest read operation in DynamoDB.

### Basic GetItem

```python
response = table.get_item(
    Key={
        "PK": "PRODUCT#001",
        "SK": "DETAILS"
    }
)

item = response.get("Item")

if item:
    print("✅ Found:", item)
else:
    print("❌ Item not found")
```

> ⚠️ **Teaching Point:** DynamoDB does NOT raise an error if the item doesn't exist. The response simply won't have an `"Item"` key. Always check with `.get("Item")`.

### GetItem with Strongly Consistent Read

```python
# Use ConsistentRead=True when you MUST have the very latest data
# (e.g. inventory checks, bank balances)
response = table.get_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    ConsistentRead=True   # costs 2x RCU but guarantees freshness
)
print(response.get("Item"))
```

### GetItem with Projection — Fetch Only Specific Attributes

```python
# Only fetch the fields you actually need — saves bandwidth & RCU cost
response = table.get_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    ProjectionExpression="SK, #n, priceUSD",
    ExpressionAttributeNames={"#n": "name"}  # 'name' is a reserved word in DynamoDB
)
print(response.get("Item"))
# → {"SK": "DETAILS", "name": "Wireless Mouse", "priceUSD": 29.99}
```

> 💡 **Reserved Words:** DynamoDB has 100s of reserved words (`name`, `status`, `count`, `size`, etc). When using them in expressions, use a placeholder like `#n` and map it in `ExpressionAttributeNames`.

---

## 3. UpdateItem — Partial Updates

`UpdateItem` modifies **only the attributes you specify** — the rest of the item stays untouched. This is the safe way to change one or more fields.

### SET — Add or Update an Attribute

```python
from boto3.dynamodb.conditions import Key
from decimal import Decimal

# Update only the price — all other attributes are untouched
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="SET priceUSD = :newPrice, updatedAt = :ts",
    ExpressionAttributeValues={
        ":newPrice": Decimal("34.99"),
        ":ts": datetime.utcnow().isoformat()
    }
)
print("✅ Price updated")
```

### SET — Add a New Attribute to an Existing Item

```python
# Add a 'discount' field that didn't exist before
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="SET discount = :d",
    ExpressionAttributeValues={":d": Decimal("10")}
)
print("✅ Discount attribute added")
```

### ADD — Atomic Counter (Increment / Decrement)

```python
# Safely increment stock by 50 — atomic, no race conditions
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="ADD stock :delta",
    ExpressionAttributeValues={":delta": 50}
)

# Decrement stock by 1 (e.g. after a sale)
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="ADD stock :delta",
    ExpressionAttributeValues={":delta": -1}
)
print("✅ Stock updated atomically")
```

> 💡 **Teaching Point:** `ADD` is atomic — two Lambda functions incrementing the counter simultaneously will both succeed without overwriting each other. This is the safe way to build counters.

### REMOVE — Delete a Specific Attribute

```python
# Remove the 'discount' attribute from the item entirely
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="REMOVE discount"
)
print("✅ Discount attribute removed")
```

### DELETE — Remove an Element from a Set

```python
# Remove "Electronics" from a String Set attribute called 'tags'
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="DELETE tags :val",
    ExpressionAttributeValues={":val": {"Electronics"}}  # must be a set
)
print("✅ Tag removed from set")
```

### Combining Multiple Operations in One UpdateItem

```python
# SET new price + REMOVE old field + ADD to counter — all in one call
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="SET priceUSD = :p, updatedAt = :ts REMOVE discount ADD viewCount :one",
    ExpressionAttributeValues={
        ":p": Decimal("27.99"),
        ":ts": datetime.utcnow().isoformat(),
        ":one": 1
    }
)
print("✅ Multi-operation update done")
```

### UpdateItem Return Values

```python
# Get the item AFTER the update
response = table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="SET priceUSD = :p",
    ExpressionAttributeValues={":p": Decimal("19.99")},
    ReturnValues="ALL_NEW"   # return complete updated item
)
print("Updated item:", response["Attributes"])
```

| ReturnValues Option | What You Get |
|---|---|
| `NONE` | Nothing (default) |
| `ALL_OLD` | Complete item before update |
| `ALL_NEW` | Complete item after update |
| `UPDATED_OLD` | Only changed attributes before update |
| `UPDATED_NEW` | Only changed attributes after update |

---

## 4. DeleteItem — Removing Items

`DeleteItem` removes a single item by its primary key.

### Basic DeleteItem

```python
table.delete_item(
    Key={
        "PK": "PRODUCT#001",
        "SK": "DETAILS"
    }
)
print("✅ Item deleted")
```

> ⚠️ **Teaching Point:** Deleting an item that doesn't exist does NOT raise an error. DynamoDB silently succeeds. Always use Condition Expressions if you want to confirm the item existed.

### DeleteItem and Get the Deleted Item Back

```python
response = table.delete_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    ReturnValues="ALL_OLD"   # get the item before it disappears
)

deleted = response.get("Attributes")
if deleted:
    print("🗑️ Deleted item was:", deleted)
else:
    print("Item didn't exist — nothing deleted")
```

### Conditional Delete — Only Delete if a Condition is Met

```python
from botocore.exceptions import ClientError

try:
    # Only delete if stock is 0 (don't delete items still in stock)
    table.delete_item(
        Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
        ConditionExpression="stock = :zero",
        ExpressionAttributeValues={":zero": 0}
    )
    print("✅ Deleted — stock was 0")

except ClientError as e:
    if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
        print("❌ Not deleted — stock is still > 0")
    else:
        raise
```

---

## 5. BatchWriteItem & BatchGetItem

Batch operations let you **read or write multiple items in a single API call**, reducing network round-trips.

### BatchGetItem — Fetch Multiple Items at Once

```python
# Fetch 3 products in one API call instead of 3 separate GetItem calls
response = dynamodb.batch_get_item(
    RequestItems={
        "Products": {
            "Keys": [
                {"PK": "PRODUCT#001", "SK": "DETAILS"},
                {"PK": "PRODUCT#002", "SK": "DETAILS"},
                {"PK": "PRODUCT#003", "SK": "DETAILS"},
            ]
        }
    }
)

items = response["Responses"]["Products"]
print(f"✅ Got {len(items)} items")
for item in items:
    print(" -", item["name"], item["priceUSD"])
```

> ⚠️ **Limits:** BatchGetItem supports up to **100 items** per call across up to 100 tables.

### Handle Unprocessed Keys (Critical!)

```python
def batch_get_with_retry(keys):
    """BatchGetItem with retry for unprocessed keys"""
    all_items = []
    remaining_keys = keys

    while remaining_keys:
        response = dynamodb.batch_get_item(
            RequestItems={
                "Products": {"Keys": remaining_keys}
            }
        )
        all_items.extend(response["Responses"].get("Products", []))

        # DynamoDB may return unprocessed keys if it gets throttled
        unprocessed = response.get("UnprocessedKeys", {})
        remaining_keys = unprocessed.get("Products", {}).get("Keys", [])

        if remaining_keys:
            print(f"⚠️ Retrying {len(remaining_keys)} unprocessed keys...")

    return all_items
```

### BatchWriteItem — Write Multiple Items at Once

```python
# Write 3 products in one API call
with table.batch_writer() as batch:
    batch.put_item(Item={
        "PK": "PRODUCT#002", "SK": "DETAILS",
        "name": "Mechanical Keyboard", "priceUSD": Decimal("89.99"), "stock": 75
    })
    batch.put_item(Item={
        "PK": "PRODUCT#003", "SK": "DETAILS",
        "name": "USB-C Hub", "priceUSD": Decimal("45.00"), "stock": 200
    })
    batch.put_item(Item={
        "PK": "PRODUCT#004", "SK": "DETAILS",
        "name": "Webcam HD", "priceUSD": Decimal("59.99"), "stock": 30
    })

print("✅ Batch write complete")
```

> 💡 **Teaching Point:** `batch_writer()` is the boto3 convenience wrapper. It automatically handles batching into groups of 25 and retries unprocessed items for you.

### BatchWriteItem — Mix Puts and Deletes

```python
with table.batch_writer() as batch:
    # Add a new product
    batch.put_item(Item={
        "PK": "PRODUCT#005", "SK": "DETAILS",
        "name": "Monitor Stand", "priceUSD": Decimal("35.00"), "stock": 60
    })
    # Delete an old one at the same time
    batch.delete_item(Key={"PK": "PRODUCT#004", "SK": "DETAILS"})

print("✅ Mixed batch (put + delete) complete")
```

### Batch Limits to Remember

```
BatchGetItem:
  ✅ Up to 100 items per call
  ✅ Across multiple tables in one call
  ❌ No filter — you get full items back (use ProjectionExpression to limit fields)

BatchWriteItem:
  ✅ Up to 25 put/delete operations per call
  ✅ Mix puts and deletes freely
  ❌ Cannot do UpdateItem in a batch (only put and delete)
  ❌ No condition expressions in batch writes
```

---

## 6. Condition Expressions

Condition Expressions let you add **guards** to any write operation — the write only succeeds if the condition is true. This is how you do safe, race-condition-free updates.

### Prevent Overwriting an Existing Item

```python
from botocore.exceptions import ClientError

def create_product_safe(product_id, name, price, stock):
    """Only create if product doesn't already exist"""
    try:
        table.put_item(
            Item={
                "PK": f"PRODUCT#{product_id}",
                "SK": "DETAILS",
                "name": name,
                "priceUSD": Decimal(str(price)),
                "stock": stock,
                "createdAt": datetime.utcnow().isoformat()
            },
            ConditionExpression="attribute_not_exists(PK)"  # fail if PK exists
        )
        print(f"✅ Product {product_id} created")

    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            print(f"❌ Product {product_id} already exists — skipped")
        else:
            raise

create_product_safe("001", "Wireless Mouse", 29.99, 150)
create_product_safe("001", "Wireless Mouse", 29.99, 150)  # second call is safely rejected
```

### Optimistic Locking — Prevent Stale Updates

```python
def update_price_safe(product_id, new_price, expected_old_price):
    """Only update price if it hasn't changed since we last read it"""
    try:
        table.update_item(
            Key={"PK": f"PRODUCT#{product_id}", "SK": "DETAILS"},
            UpdateExpression="SET priceUSD = :new",
            ConditionExpression="priceUSD = :old",   # only update if price still matches
            ExpressionAttributeValues={
                ":new": Decimal(str(new_price)),
                ":old": Decimal(str(expected_old_price))
            }
        )
        print(f"✅ Price updated to {new_price}")

    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            print("❌ Price changed by someone else — please re-read and retry")
        else:
            raise

update_price_safe("001", 24.99, 29.99)   # succeeds if price is still 29.99
update_price_safe("001", 19.99, 29.99)   # fails — price is now 24.99, not 29.99
```

### Common Condition Expression Functions

```python
# Condition               Meaning
# ──────────────────────────────────────────────────────────────────
# attribute_exists(PK)          → item must exist
# attribute_not_exists(PK)      → item must NOT exist (safe create)
# attribute_type(field, :type)  → field must be of given type
# begins_with(SK, :prefix)      → SK must start with prefix
# contains(tags, :val)          → list/set must contain value
# size(field) < :n              → attribute length/size check

# Example: only update if item exists AND stock is above 0
table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="ADD stock :delta",
    ConditionExpression="attribute_exists(PK) AND stock > :zero",
    ExpressionAttributeValues={
        ":delta": -1,
        ":zero": 0
    }
)
```

---

## 7. Hands-On: Full CRUD Workflow

Run this end-to-end script to see all CRUD operations in action on your `Products` table.

### AWS Console — Explore Items Visually

After running the Python script below:
1. Go to your **Products** table in the DynamoDB console
2. Click **"Explore table items"**
3. Watch items appear, change, and disappear as you run each step

### Full Python CRUD Script

```python
import boto3
from boto3.dynamodb.conditions import Attr
from botocore.exceptions import ClientError
from datetime import datetime
from decimal import Decimal

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("Products")

def log(msg): print(f"\n{'─'*50}\n{msg}")


# ── STEP 1: CREATE ──────────────────────────────────
log("STEP 1: Creating products with PutItem")

table.put_item(Item={
    "PK": "PRODUCT#001", "SK": "DETAILS",
    "name": "Wireless Mouse",
    "brand": "Logitech",
    "priceUSD": Decimal("29.99"),
    "stock": 150,
    "category": "Electronics",
    "createdAt": datetime.utcnow().isoformat()
})
print("✅ Created PRODUCT#001")

table.put_item(Item={
    "PK": "PRODUCT#002", "SK": "DETAILS",
    "name": "Mechanical Keyboard",
    "brand": "Keychron",
    "priceUSD": Decimal("89.99"),
    "stock": 75,
    "category": "Electronics",
    "createdAt": datetime.utcnow().isoformat()
})
print("✅ Created PRODUCT#002")


# ── STEP 2: READ ────────────────────────────────────
log("STEP 2: Reading a single item with GetItem")

response = table.get_item(Key={"PK": "PRODUCT#001", "SK": "DETAILS"})
item = response.get("Item")
print("Fetched:", json.dumps(item, default=str, indent=2))


# ── STEP 3: UPDATE ──────────────────────────────────
log("STEP 3: Updating price and stock with UpdateItem")

response = table.update_item(
    Key={"PK": "PRODUCT#001", "SK": "DETAILS"},
    UpdateExpression="SET priceUSD = :p, updatedAt = :ts ADD stock :delta",
    ExpressionAttributeValues={
        ":p": Decimal("24.99"),
        ":ts": datetime.utcnow().isoformat(),
        ":delta": -10    # sold 10 units
    },
    ReturnValues="ALL_NEW"
)
print("Updated item:", json.dumps(response["Attributes"], default=str, indent=2))


# ── STEP 4: SAFE CREATE with Condition ──────────────
log("STEP 4: Safe create — prevent duplicate with condition expression")

for attempt in range(2):
    try:
        table.put_item(
            Item={"PK": "PRODUCT#003", "SK": "DETAILS", "name": "USB-C Hub", "priceUSD": Decimal("45.00"), "stock": 200},
            ConditionExpression="attribute_not_exists(PK)"
        )
        print(f"✅ Attempt {attempt+1}: Product created")
    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            print(f"❌ Attempt {attempt+1}: Already exists — skipped safely")
        else:
            raise


# ── STEP 5: BATCH WRITE ─────────────────────────────
log("STEP 5: BatchWrite — create 3 more products at once")

with table.batch_writer() as batch:
    for i, (name, price, stock) in enumerate([
        ("Monitor Stand", "35.00", 60),
        ("Webcam HD",     "59.99", 30),
        ("Desk Lamp LED", "22.00", 90),
    ], start=4):
        batch.put_item(Item={
            "PK": f"PRODUCT#00{i}", "SK": "DETAILS",
            "name": name,
            "priceUSD": Decimal(price),
            "stock": stock,
            "createdAt": datetime.utcnow().isoformat()
        })
print("✅ Batch write done — 3 products added")


# ── STEP 6: BATCH READ ──────────────────────────────
log("STEP 6: BatchGet — read 3 products in one call")

response = dynamodb.batch_get_item(
    RequestItems={
        "Products": {
            "Keys": [
                {"PK": "PRODUCT#004", "SK": "DETAILS"},
                {"PK": "PRODUCT#005", "SK": "DETAILS"},
                {"PK": "PRODUCT#006", "SK": "DETAILS"},
            ],
            "ProjectionExpression": "PK, #n, priceUSD",
            "ExpressionAttributeNames": {"#n": "name"}
        }
    }
)
for item in response["Responses"]["Products"]:
    print(f"  {item['PK']} → {item['name']} @ ${item['priceUSD']}")


# ── STEP 7: DELETE ──────────────────────────────────
log("STEP 7: Delete a product — only if stock is 0")

# First drain the stock
table.update_item(
    Key={"PK": "PRODUCT#006", "SK": "DETAILS"},
    UpdateExpression="SET stock = :zero",
    ExpressionAttributeValues={":zero": 0}
)

try:
    table.delete_item(
        Key={"PK": "PRODUCT#006", "SK": "DETAILS"},
        ConditionExpression="stock = :zero",
        ExpressionAttributeValues={":zero": 0},
        ReturnValues="ALL_OLD"  # NOTE: not supported on delete, use without or check docs
    )
    print("✅ PRODUCT#006 deleted (stock was 0)")
except ClientError as e:
    if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
        print("❌ Not deleted — stock not zero")
    else:
        raise

log("🎉 Full CRUD walkthrough complete!")
```

---

## Section Summary

| Operation | Method | Key Behaviour |
|---|---|---|
| **PutItem** | Full item write | Overwrites entire item silently — use carefully |
| **GetItem** | Single key lookup | Returns `None` if not found — always check `.get("Item")` |
| **UpdateItem** | Partial attribute update | Only touches specified fields — safe for partial edits |
| **SET** | Add / update attribute | Adds new field or changes existing value |
| **ADD** | Atomic increment | Race-condition-safe counter updates |
| **REMOVE** | Delete an attribute | Removes field from item without deleting item |
| **DELETE** | Remove from set | Removes element from SS / NS / BS set |
| **DeleteItem** | Remove full item | Silent no-op if item doesn't exist |
| **BatchGetItem** | Multi-key read | Up to 100 items per call · always handle `UnprocessedKeys` |
| **BatchWriteItem** | Multi-item put/delete | Up to 25 ops per call · no UpdateItem support in batch |
| **Condition Expressions** | Guard all writes | Use `attribute_not_exists` for safe create · optimistic locking pattern |

---

*YouTube Reference · DynamoDB Series · Section 03 of 08*

---
---

# Section 04 — Querying & Scanning

> 🎯 **Goal:** Understand the difference between Query and Scan, how to filter results, paginate through large datasets, and why choosing the wrong one can destroy your performance and cost.

---

## Table of Contents

1. [Query vs Scan — The Core Difference](#1-query-vs-scan--the-core-difference)
2. [Query — Key Condition Expressions](#2-query--key-condition-expressions)
3. [Filter Expressions](#3-filter-expressions)
4. [Projection Expressions](#4-projection-expressions)
5. [Pagination with LastEvaluatedKey](#5-pagination-with-lastevaluatedkey)
6. [Scan — When and How](#6-scan--when-and-how)
7. [Parallel Scan](#7-parallel-scan)
8. [Hands-On: Query & Scan in Action](#8-hands-on-query--scan-in-action)

---

## Setup — Table Used in This Section

All examples use an `Orders` table:
- **Partition Key:** `PK` (String)
- **Sort Key:** `SK` (String)
- **Capacity Mode:** On-Demand

**AWS Console Steps:**
1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Table name: `Orders` · PK: `PK` (String) · SK: `SK` (String)
4. Settings → Customize → Capacity: **On-demand**
5. Click **"Create table"**

**Seed data — run this first before all examples:**

```python
import boto3
from decimal import Decimal
from datetime import datetime, timedelta

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("Orders")

# Seed orders for 3 users across different dates and statuses
orders = [
    ("USER#1", "ORDER#2024-01-10#001", "2024-01-10", "DELIVERED", Decimal("59.99"),  "Electronics"),
    ("USER#1", "ORDER#2024-01-15#002", "2024-01-15", "SHIPPED",   Decimal("120.00"), "Books"),
    ("USER#1", "ORDER#2024-01-20#003", "2024-01-20", "PENDING",   Decimal("9.99"),   "Books"),
    ("USER#1", "ORDER#2024-02-01#004", "2024-02-01", "DELIVERED", Decimal("249.00"), "Electronics"),
    ("USER#2", "ORDER#2024-01-12#005", "2024-01-12", "DELIVERED", Decimal("34.50"),  "Clothing"),
    ("USER#2", "ORDER#2024-01-18#006", "2024-01-18", "CANCELLED", Decimal("75.00"),  "Electronics"),
    ("USER#2", "ORDER#2024-02-05#007", "2024-02-05", "PENDING",   Decimal("15.00"),  "Books"),
    ("USER#3", "ORDER#2024-01-22#008", "2024-01-22", "SHIPPED",   Decimal("500.00"), "Electronics"),
    ("USER#3", "ORDER#2024-02-10#009", "2024-02-10", "DELIVERED", Decimal("88.00"),  "Clothing"),
]

with table.batch_writer() as batch:
    for pk, sk, date, status, total, category in orders:
        batch.put_item(Item={
            "PK": pk,
            "SK": sk,
            "orderDate": date,
            "status": status,
            "totalUSD": total,
            "category": category,
        })

print("✅ Seed data inserted — 9 orders across 3 users")
```

---

## 1. Query vs Scan — The Core Difference

This is the **most important concept in this section**. Getting it wrong means slow queries and surprise bills.

### The Mental Model

```
QUERY  →  "Find orders for USER#1 in January"
            Reads ONLY the partition for USER#1
            Fast. Cheap. Targeted.

SCAN   →  "Find all PENDING orders across all users"
            Reads EVERY item in the entire table
            Slow. Expensive. Use sparingly.
```

### Visual Difference

```
Table with 4 partitions (4 users):

┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  USER#1      │  │  USER#2      │  │  USER#3      │  │  USER#4      │
│  ORDER#001   │  │  ORDER#005   │  │  ORDER#008   │  │  ORDER#010   │
│  ORDER#002   │  │  ORDER#006   │  │  ORDER#009   │  │  ORDER#011   │
│  ORDER#003   │  │  ORDER#007   │  │              │  │              │
│  ORDER#004   │  │              │  │              │  │              │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

QUERY (PK = "USER#1"):    reads only ████ first partition  ← efficient
SCAN:                     reads ████ ████ ████ ████ all 4  ← expensive
```

### Cost Comparison Example

```
Table: 1 million orders, 10,000 users, average item = 1 KB

QUERY for one user's orders (avg 100 orders = 100 KB):
  RCUs consumed = ceil(100 KB / 4 KB) = 25 RCUs

SCAN of entire table (1 million items = 1,000,000 KB):
  RCUs consumed = ceil(1,000,000 KB / 4 KB) = 250,000 RCUs
  Cost difference = 10,000x more expensive!
```

> ⚠️ **Teaching Point:** A Filter Expression on a Scan does NOT reduce RCU cost. DynamoDB reads ALL items first, THEN filters. You pay for every byte read, not every byte returned.

### Quick Decision Guide

```
Use QUERY when:
  ✅ You know the Partition Key
  ✅ You want all items in a partition (or a range of them)
  ✅ Production traffic — always prefer Query

Use SCAN when:
  ✅ One-time data migrations or exports
  ✅ Admin scripts on small tables (< 1,000 items)
  ✅ Analytics jobs that genuinely need all data
  ❌ NEVER in a user-facing API endpoint
  ❌ NEVER in a Lambda triggered by user actions
```

---

## 2. Query — Key Condition Expressions

A Query always requires a **Partition Key**. The Sort Key is optional and can be used to narrow the results within that partition.

### Basic Query — All Items for a Partition Key

```python
from boto3.dynamodb.conditions import Key

# Get ALL orders for USER#1
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1")
)

print(f"Found {response['Count']} orders")
for item in response["Items"]:
    print(f"  {item['SK']} → {item['status']} → ${item['totalUSD']}")
```

### Sort Key Operators

```python
# = (equals)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1") & Key("SK").eq("ORDER#2024-01-15#002")
)

# begins_with — all orders starting with a prefix
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1") & Key("SK").begins_with("ORDER#2024-01")
)
print("January orders:", response["Count"])

# between — orders in a date range (inclusive)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1") & Key("SK").between(
        "ORDER#2024-01-01",
        "ORDER#2024-01-31#zzz"   # 'zzz' ensures we catch all orders on Jan 31
    )
)
print("Orders in January:", response["Count"])

# gt / gte / lt / lte — comparison operators
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1") & Key("SK").gt("ORDER#2024-01-15")
)
print("Orders after Jan 15:", response["Count"])
```

> 💡 **Teaching Point:** `begins_with` on a date-formatted Sort Key is one of the most powerful patterns in DynamoDB. Format dates as `YYYY-MM-DD` so lexicographic sort = chronological sort.

### Sort Order — Ascending vs Descending

```python
# Default: ascending (oldest first)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1")
)

# Descending: newest first (great for "get latest N orders")
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    ScanIndexForward=False   # False = descending order
)

print("Latest order:", response["Items"][0]["SK"])
```

### Limit — Fetch Only N Items

```python
# Get only the 3 most recent orders for USER#1
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    ScanIndexForward=False,  # newest first
    Limit=3                  # stop after reading 3 items
)

for item in response["Items"]:
    print(item["SK"], item["status"])
```

> ⚠️ **Teaching Point:** `Limit` caps the number of items **read** before filtering — not the number returned. If you set `Limit=3` and have a FilterExpression, you might get fewer than 3 results back because some were filtered out after reading.

---

## 3. Filter Expressions

Filter Expressions let you narrow results **after** DynamoDB reads them. They work on any attribute — not just keys.

### Basic Filter Expression

```python
# Get all USER#1 orders that are DELIVERED
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    FilterExpression=Attr("status").eq("DELIVERED")
)

print(f"Delivered orders: {response['Count']}")
print(f"Items scanned:    {response['ScannedCount']}")  # total read before filter
for item in response["Items"]:
    print(f"  {item['SK']} → ${item['totalUSD']}")
```

> ⚠️ **Teaching Point:** Notice `Count` vs `ScannedCount`. DynamoDB read ALL of USER#1's orders (ScannedCount), then filtered down to DELIVERED ones (Count). You paid RCUs for ALL of them.

### Multiple Conditions in Filter

```python
from boto3.dynamodb.conditions import Attr

# Orders that are DELIVERED AND over $50
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    FilterExpression=Attr("status").eq("DELIVERED") & Attr("totalUSD").gt(Decimal("50"))
)
print("High-value delivered orders:", response["Count"])

# Orders that are PENDING OR SHIPPED
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    FilterExpression=Attr("status").eq("PENDING") | Attr("status").eq("SHIPPED")
)
print("Active orders:", response["Count"])

# Orders in Electronics category with total > $100
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    FilterExpression=Attr("category").eq("Electronics") & Attr("totalUSD").gt(Decimal("100"))
)
print("Big electronics orders:", response["Count"])
```

### Filter Expression Operators Reference

```python
# Comparison
Attr("status").eq("DELIVERED")          # =
Attr("totalUSD").gt(Decimal("50"))      # >
Attr("totalUSD").gte(Decimal("50"))     # >=
Attr("totalUSD").lt(Decimal("100"))     # <
Attr("totalUSD").lte(Decimal("100"))    # <=
Attr("totalUSD").ne(Decimal("0"))       # !=

# Range
Attr("totalUSD").between(Decimal("10"), Decimal("100"))

# String
Attr("status").begins_with("DELI")
Attr("category").contains("Electro")   # works on strings AND lists

# Existence
Attr("discount").exists()
Attr("discount").not_exists()

# Type check
Attr("totalUSD").attribute_type("N")   # N=Number, S=String, BOOL=Boolean, L=List, M=Map
```

---

## 4. Projection Expressions

Projection Expressions tell DynamoDB to return **only specific attributes** — reducing payload size and network cost.

```python
# Fetch only SK, status and totalUSD — skip the rest
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    ProjectionExpression="SK, #st, totalUSD",
    ExpressionAttributeNames={"#st": "status"}   # 'status' is a reserved word
)

for item in response["Items"]:
    print(item)
# → {"SK": "ORDER#...", "status": "DELIVERED", "totalUSD": Decimal("59.99")}
# Note: PK, orderDate, category are NOT returned
```

> 💡 **Teaching Point:** Projection does NOT reduce RCU cost — DynamoDB still reads the full item. But it reduces the **response payload size**, which saves bandwidth and speeds up deserialization in your app.

---

## 5. Pagination with LastEvaluatedKey

DynamoDB returns a **maximum of 1 MB of data per call**. If your result exceeds 1 MB, DynamoDB automatically paginates — you must handle this explicitly.

### How Pagination Works

```
First call  →  returns Items + LastEvaluatedKey (if more pages exist)
Second call →  pass LastEvaluatedKey as ExclusiveStartKey
Third call  →  repeat until LastEvaluatedKey is absent (last page)
```

### Manual Pagination

```python
# Fetch all orders for USER#1 across multiple pages
def get_all_orders(user_id):
    all_items = []
    last_key = None

    while True:
        kwargs = {
            "KeyConditionExpression": Key("PK").eq(user_id)
        }
        if last_key:
            kwargs["ExclusiveStartKey"] = last_key   # continue from last page

        response = table.query(**kwargs)
        all_items.extend(response["Items"])

        last_key = response.get("LastEvaluatedKey")  # None if last page
        print(f"  Page fetched — {len(response['Items'])} items, more: {bool(last_key)}")

        if not last_key:
            break

    return all_items

orders = get_all_orders("USER#1")
print(f"\n✅ Total orders fetched: {len(orders)}")
```

### Page-by-Page API (Frontend Cursor Pattern)

```python
# Return one page + a cursor the frontend can send back for the next page
import json, base64

def get_orders_page(user_id, page_size=3, cursor=None):
    kwargs = {
        "KeyConditionExpression": Key("PK").eq(user_id),
        "Limit": page_size,
        "ScanIndexForward": False  # newest first
    }

    # Decode cursor from frontend (base64-encoded LastEvaluatedKey)
    if cursor:
        kwargs["ExclusiveStartKey"] = json.loads(base64.b64decode(cursor))

    response = table.query(**kwargs)

    # Encode next cursor for frontend
    next_cursor = None
    if response.get("LastEvaluatedKey"):
        next_cursor = base64.b64encode(
            json.dumps(response["LastEvaluatedKey"], default=str).encode()
        ).decode()

    return {
        "items": response["Items"],
        "nextCursor": next_cursor,   # None means last page
        "count": response["Count"]
    }

# Simulate frontend paging through results
cursor = None
page = 1
while True:
    result = get_orders_page("USER#1", page_size=2, cursor=cursor)
    print(f"Page {page}: {[i['SK'] for i in result['items']]}")
    cursor = result["nextCursor"]
    page += 1
    if not cursor:
        print("Last page reached.")
        break
```

### AWS Console — Paginating Visually

1. Go to **Orders** table → **"Explore table items"**
2. Run a Query with a small **"Page size"** (e.g. 2)
3. Click **"Next"** — observe the console fetching the next page
4. This is exactly what `LastEvaluatedKey` does under the hood

---

## 6. Scan — When and How

A Scan reads **every item** in the table. Use it only when you genuinely need all the data.

### Basic Scan

```python
# Scan the entire Orders table
response = table.scan()

print(f"Total items in table: {response['Count']}")
print(f"Total bytes scanned:  {response['ScannedCount']}")
for item in response["Items"]:
    print(f"  {item['PK']} | {item['SK']} | {item['status']}")
```

### Scan with Filter Expression

```python
# Find ALL pending orders across ALL users
response = table.scan(
    FilterExpression=Attr("status").eq("PENDING")
)

print(f"Pending orders found: {response['Count']}")
print(f"Total items scanned:  {response['ScannedCount']}")  # you paid for ALL of these
for item in response["Items"]:
    print(f"  {item['PK']} → {item['SK']} → ${item['totalUSD']}")
```

### Full Table Scan with Pagination (Handle 1 MB Limit)

```python
def scan_all_items(filter_expression=None):
    """Scan entire table handling pagination automatically"""
    all_items = []
    last_key = None

    while True:
        kwargs = {}
        if filter_expression:
            kwargs["FilterExpression"] = filter_expression
        if last_key:
            kwargs["ExclusiveStartKey"] = last_key

        response = table.scan(**kwargs)
        all_items.extend(response["Items"])
        last_key = response.get("LastEvaluatedKey")
        print(f"  Scanned page — {response['ScannedCount']} read, {response['Count']} matched")

        if not last_key:
            break

    return all_items

# All DELIVERED orders across entire table
delivered = scan_all_items(Attr("status").eq("DELIVERED"))
print(f"\n✅ Total DELIVERED orders: {len(delivered)}")
```

---

## 7. Parallel Scan

For large tables (millions of items), a sequential scan is slow. Parallel Scan lets you **split the table into segments** and scan them simultaneously with multiple threads.

```
Sequential Scan:  [─────────────────────────────────────] 1 worker
Parallel Scan:    [──────────] [──────────] [──────────]  3 workers (3x faster)
                   Segment 0   Segment 1    Segment 2
```

### Parallel Scan with Python Threading

```python
import threading
from boto3.dynamodb.conditions import Attr

def scan_segment(segment, total_segments, results, filter_expr=None):
    """Scan one segment of the table"""
    items = []
    last_key = None

    while True:
        kwargs = {
            "Segment": segment,
            "TotalSegments": total_segments
        }
        if filter_expr:
            kwargs["FilterExpression"] = filter_expr
        if last_key:
            kwargs["ExclusiveStartKey"] = last_key

        response = table.scan(**kwargs)
        items.extend(response["Items"])
        last_key = response.get("LastEvaluatedKey")

        if not last_key:
            break

    results[segment] = items
    print(f"  ✅ Segment {segment} done — {len(items)} items")

def parallel_scan(total_segments=3, filter_expr=None):
    results = {}
    threads = []

    for seg in range(total_segments):
        t = threading.Thread(
            target=scan_segment,
            args=(seg, total_segments, results, filter_expr)
        )
        threads.append(t)
        t.start()

    for t in threads:
        t.join()

    # Merge all segment results
    all_items = []
    for seg in range(total_segments):
        all_items.extend(results.get(seg, []))
    return all_items

# Parallel scan for all Electronics orders
print("Starting parallel scan across 3 segments...")
electronics = parallel_scan(total_segments=3, filter_expr=Attr("category").eq("Electronics"))
print(f"✅ Found {len(electronics)} Electronics orders")
```

> 💡 **Teaching Point:** The right number of segments depends on your table size and provisioned throughput. Too many segments can cause throttling. A good rule of thumb: **1 segment per 2 GB of table data**, or match the number of available CPU cores.

---

## 8. Hands-On: Query & Scan in Action

### AWS Console — Running Queries Visually

1. Go to **Orders** table → **"Explore table items"**
2. Switch from **"Scan"** to **"Query"** in the dropdown
3. Enter Partition key: `USER#1`
4. Click **"Run"** — see only USER#1's orders returned
5. Now add Sort key condition: `begins_with` → `ORDER#2024-01`
6. Click **"Run"** — see only January orders
7. Switch back to **"Scan"** → add Filter: `status = DELIVERED`
8. Observe `ScannedCount` vs `Count` — feel the difference

### Python — Full Query & Scan Comparison Script

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from decimal import Decimal
import time

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("Orders")

def log(msg): print(f"\n{'─'*55}\n{msg}")


# ── QUERY 1: All orders for a user ──────────────────────
log("QUERY 1 — All orders for USER#1")
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1")
)
print(f"Items returned: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['SK']} | {item['status']} | ${item['totalUSD']}")


# ── QUERY 2: January orders only (begins_with) ──────────
log("QUERY 2 — USER#1 orders in January (begins_with)")
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1") & Key("SK").begins_with("ORDER#2024-01")
)
print(f"January orders: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['SK']} | ${item['totalUSD']}")


# ── QUERY 3: Most recent 2 orders (ScanIndexForward=False) ──
log("QUERY 3 — 2 most recent orders for USER#1")
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    ScanIndexForward=False,
    Limit=2
)
print(f"Latest {response['Count']} orders:")
for item in response["Items"]:
    print(f"  {item['SK']} | {item['status']}")


# ── QUERY 4: With Filter — Delivered orders over $50 ────
log("QUERY 4 — USER#1 DELIVERED orders over $50 (with filter)")
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    FilterExpression=Attr("status").eq("DELIVERED") & Attr("totalUSD").gt(Decimal("50"))
)
print(f"Scanned: {response['ScannedCount']} | Matched: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['SK']} | ${item['totalUSD']}")


# ── QUERY 5: Projection — only return selected fields ────
log("QUERY 5 — Projection (only SK + status + total)")
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#1"),
    ProjectionExpression="SK, #st, totalUSD",
    ExpressionAttributeNames={"#st": "status"}
)
print("Projected items:")
for item in response["Items"]:
    print(f"  {item}")


# ── PAGINATION: Page through USER#1 orders ───────────────
log("PAGINATION — Fetch USER#1 orders 2 at a time")
last_key = None
page = 1
while True:
    kwargs = {
        "KeyConditionExpression": Key("PK").eq("USER#1"),
        "Limit": 2
    }
    if last_key:
        kwargs["ExclusiveStartKey"] = last_key

    response = table.query(**kwargs)
    print(f"  Page {page}: {[i['SK'] for i in response['Items']]}")

    last_key = response.get("LastEvaluatedKey")
    page += 1
    if not last_key:
        print("  No more pages.")
        break


# ── SCAN: All PENDING orders across ALL users ─────────────
log("SCAN — All PENDING orders across entire table")
response = table.scan(
    FilterExpression=Attr("status").eq("PENDING")
)
print(f"Scanned: {response['ScannedCount']} items | Found: {response['Count']} PENDING")
for item in response["Items"]:
    print(f"  {item['PK']} | {item['SK']} | ${item['totalUSD']}")


# ── COST AWARENESS ────────────────────────────────────────
log("COST AWARENESS — Query vs Scan comparison")
print("""
  QUERY for USER#1 orders → read only 1 partition
    ScannedCount = 4 items = 4 KB ≈ 1 RCU

  SCAN for PENDING across all users → read entire table
    ScannedCount = 9 items = 9 KB ≈ 3 RCUs

  At 1 million items in table:
    QUERY = still ~4 items = ~1 RCU
    SCAN  = 1,000,000 items = ~250,000 RCUs  ← 250,000x more expensive!
""")

print("🎉 Query & Scan demo complete!")
```

---

## Section Summary

| Concept | Key Takeaway |
|---|---|
| **Query** | Reads one partition only · requires Partition Key · fast and cheap |
| **Scan** | Reads entire table · use only for admin tasks / migrations |
| **Key Condition** | Applied on PK and SK · determines what DynamoDB reads |
| **Filter Expression** | Applied AFTER read · does NOT reduce RCU cost |
| **begins_with** | Most powerful SK operator · enables date-range and prefix queries |
| **ScanIndexForward=False** | Reverse sort order · use for "get latest N" patterns |
| **Limit** | Caps items READ (before filter) · not items returned |
| **ScannedCount vs Count** | ScannedCount = items read (what you pay for) · Count = items returned |
| **LastEvaluatedKey** | DynamoDB's pagination cursor · always handle it in production |
| **Projection Expression** | Reduces response payload · does NOT reduce RCU cost |
| **Parallel Scan** | Splits table into segments for faster full-table ETL jobs |

---

*YouTube Reference · DynamoDB Series · Section 04 of 08*

---
---

# Section 05 — Indexes: GSI & LSI

> 🎯 **Goal:** Understand how Global Secondary Indexes (GSI) and Local Secondary Indexes (LSI) unlock flexible query patterns beyond your primary key — and learn when and how to use each one.

---

## Table of Contents

1. [Why Indexes Exist](#1-why-indexes-exist)
2. [Local Secondary Index (LSI)](#2-local-secondary-index-lsi)
3. [Global Secondary Index (GSI)](#3-global-secondary-index-gsi)
4. [GSI vs LSI — When to Use Which](#4-gsi-vs-lsi--when-to-use-which)
5. [Index Projections — KEYS_ONLY, INCLUDE, ALL](#5-index-projections--keys_only-include-all)
6. [Sparse Index Pattern](#6-sparse-index-pattern)
7. [Hands-On: Build and Query Indexes](#7-hands-on-build-and-query-indexes)

---

## Setup — Table Used in This Section

All examples use an `Employees` table that models a company's HR data — a real-world scenario with multiple access patterns.

**Table design:**
- **PK:** `PK` (String) — e.g. `EMPLOYEE#emp_001`
- **SK:** `SK` (String) — e.g. `PROFILE`
- **department** attribute — for GSI queries
- **salary** attribute — for LSI range queries
- **isManager** attribute — for Sparse Index pattern

### Create Table in AWS Console

1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Table name: `Employees` · PK: `PK` (String) · SK: `SK` (String)
4. Settings → **Customize settings** → Capacity: **On-demand**
5. Scroll to **"Secondary indexes"** — we'll add indexes here shortly
6. Click **"Create table"**

**Python client setup:**

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from decimal import Decimal
from datetime import datetime

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("Employees")
```

**Seed data — run this before all examples:**

```python
employees = [
    ("emp_001", "Alice",   "Engineering", "New York",  Decimal("95000"),  True,  "2021-03-15"),
    ("emp_002", "Bob",     "Engineering", "London",    Decimal("88000"),  False, "2022-06-01"),
    ("emp_003", "Carol",   "Marketing",   "New York",  Decimal("72000"),  True,  "2020-11-20"),
    ("emp_004", "David",   "Marketing",   "Berlin",    Decimal("68000"),  False, "2023-01-10"),
    ("emp_005", "Eve",     "Engineering", "New York",  Decimal("105000"), True,  "2019-07-08"),
    ("emp_006", "Frank",   "HR",          "London",    Decimal("61000"),  False, "2022-09-15"),
    ("emp_007", "Grace",   "HR",          "New York",  Decimal("64000"),  True,  "2021-05-30"),
    ("emp_008", "Hank",    "Engineering", "Berlin",    Decimal("91000"),  False, "2020-04-22"),
    ("emp_009", "Ivy",     "Marketing",   "London",    Decimal("75000"),  False, "2023-03-01"),
]

with table.batch_writer() as batch:
    for emp_id, name, dept, city, salary, is_mgr, joined in employees:
        item = {
            "PK":         f"EMPLOYEE#{emp_id}",
            "SK":         "PROFILE",
            "employeeId": emp_id,
            "name":       name,
            "department": dept,
            "city":       city,
            "salary":     salary,
            "joinedAt":   joined,
        }
        # Only managers get the 'isManager' attribute (for Sparse Index demo)
        if is_mgr:
            item["isManager"] = True
        batch.put_item(Item=item)

print("✅ Seed data inserted — 9 employees")
```

---

## 1. Why Indexes Exist

### The Problem with Only a Primary Key

With our `Employees` table, we can efficiently answer:
- ✅ "Get employee `emp_001`" — direct `GetItem` by PK

But we **cannot** efficiently answer:
- ❌ "Get all employees in Engineering" — needs a Scan (reads whole table)
- ❌ "Get all employees in New York earning > $80K" — needs a Scan
- ❌ "Get employees sorted by salary within a department" — impossible without an index

### How Indexes Solve This

An **index** is a separate, automatically-maintained copy of your data with a **different key structure** — allowing you to Query on attributes that aren't your table's primary key.

```
Main Table:                    GSI (dept-index):
PK = EMPLOYEE#emp_001          PK = Engineering
SK = PROFILE                   SK = EMPLOYEE#emp_001
name = Alice            ←──►   name = Alice
department = Engineering       salary = 95000
salary = 95000

Now you can Query: "all employees in Engineering"
→ Query the GSI with PK = "Engineering"
```

DynamoDB automatically keeps the index in sync whenever you write to the main table.

### Two Types of Indexes

| | LSI | GSI |
|---|---|---|
| Full name | Local Secondary Index | Global Secondary Index |
| Partition Key | Same as table | Any attribute |
| Sort Key | Different from table | Any attribute |
| When to create | At table creation ONLY | Anytime (even after data exists) |
| Consistency | Strongly OR eventually | Eventually consistent only |
| Capacity | Shares table capacity | Has its own separate capacity |
| Limit | 5 per table | 20 per table |

---

## 2. Local Secondary Index (LSI)

An LSI uses the **same Partition Key** as the base table but a **different Sort Key**. It lets you sort and query items within a partition differently.

### Key Rules

```
✅ Same PK as the main table
✅ Different SK — must be a different attribute
✅ Strongly consistent reads are possible (unlike GSI)
⚠️ Must be defined at TABLE CREATION — cannot add later
⚠️ Shares read/write capacity with the main table
⚠️ 10 GB limit per partition (PK value)
⚠️ Maximum 5 LSIs per table
```

### Use Case for Our Table

**Access pattern:** "Get all employees in a department, sorted by salary (low to high / high to low)"

Our table's SK is `"PROFILE"` — a fixed string. We need a new index where SK = `salary` so we can sort by it.

### Creating an LSI in AWS Console

1. Go to your **Employees** table → **"Indexes"** tab
2. ⚠️ LSIs cannot be added after creation — you would need to recreate the table
3. For this demo, we'll use a GSI instead (which can be added any time)

> 💡 **Teaching Point:** This is a critical LSI limitation. If you think you might need an LSI later, add it at table creation even if you don't use it immediately. You cannot add it afterwards.

### Creating a Table WITH an LSI (Python)

```python
import boto3

client = boto3.client("dynamodb", region_name="us-east-1")

# Create table with an LSI defined at creation time
client.create_table(
    TableName="EmployeesWithLSI",
    AttributeDefinitions=[
        {"AttributeName": "PK",     "AttributeType": "S"},
        {"AttributeName": "SK",     "AttributeType": "S"},
        {"AttributeName": "salary", "AttributeType": "N"},  # LSI sort key
    ],
    KeySchema=[
        {"AttributeName": "PK", "KeyType": "HASH"},
        {"AttributeName": "SK", "KeyType": "RANGE"},
    ],
    LocalSecondaryIndexes=[
        {
            "IndexName": "salary-index",
            "KeySchema": [
                {"AttributeName": "PK",     "KeyType": "HASH"},   # same as table
                {"AttributeName": "salary", "KeyType": "RANGE"},  # different SK
            ],
            "Projection": {"ProjectionType": "ALL"}
        }
    ],
    BillingMode="PAY_PER_REQUEST"
)
print("✅ Table with LSI created")
```

### Querying an LSI (Python)

```python
# Using the LSI: get all employees in Engineering sorted by salary
response = table.query(
    IndexName="salary-index",         # ← specify the LSI name
    KeyConditionExpression=Key("PK").eq("DEPT#Engineering"),
    ScanIndexForward=True             # True = lowest salary first
)

print("Engineering employees by salary:")
for emp in response["Items"]:
    print(f"  {emp['name']} — ${emp['salary']}")

# Get top earners (highest salary first)
response = table.query(
    IndexName="salary-index",
    KeyConditionExpression=Key("PK").eq("DEPT#Engineering"),
    ScanIndexForward=False            # False = highest salary first
)
print("\nTop earners in Engineering:")
for emp in response["Items"][:3]:
    print(f"  {emp['name']} — ${emp['salary']}")
```

---

## 3. Global Secondary Index (GSI)

A GSI uses a **completely different Partition Key and Sort Key** from the base table. It creates an entirely new query dimension across your data.

### Key Rules

```
✅ Any attribute can be the GSI Partition Key
✅ Any attribute can be the GSI Sort Key (optional)
✅ Can be added AFTER table creation (unlike LSI)
✅ Can be deleted and recreated if needed
⚠️ Eventually consistent reads only (no strongly consistent option)
⚠️ Has its own read/write capacity (separate from table)
⚠️ Items without the GSI key attributes are NOT included in the index
⚠️ Maximum 20 GSIs per table
```

### Use Case for Our Table

**Access patterns we want to support:**
1. "Get all employees in the Engineering department"
2. "Get all employees in Engineering, sorted by joinedAt (tenure)"
3. "Get all employees in New York"

We'll create a **GSI on `department` (PK) + `joinedAt` (SK)** to support patterns 1 and 2.

### Creating a GSI in AWS Console

1. Go to **Employees** table → **"Indexes"** tab
2. Click **"Create index"**
3. Fill in:
   - **Partition key:** `department` → Type: String
   - **Sort key:** `joinedAt` → Type: String
   - **Index name:** `department-joinedAt-index`
   - **Attribute projections:** All
4. Click **"Create index"**
5. Wait ~1–2 minutes for status to show **"Active"**

### Creating a GSI in Python

```python
client = boto3.client("dynamodb", region_name="us-east-1")

# Add a GSI to the existing Employees table
client.update_table(
    TableName="Employees",
    AttributeDefinitions=[
        {"AttributeName": "department", "AttributeType": "S"},
        {"AttributeName": "joinedAt",   "AttributeType": "S"},
    ],
    GlobalSecondaryIndexUpdates=[
        {
            "Create": {
                "IndexName": "department-joinedAt-index",
                "KeySchema": [
                    {"AttributeName": "department", "KeyType": "HASH"},
                    {"AttributeName": "joinedAt",   "KeyType": "RANGE"},
                ],
                "Projection": {"ProjectionType": "ALL"},
                "BillingMode": "PAY_PER_REQUEST"
            }
        }
    ]
)
print("✅ GSI creation initiated — wait ~1 minute for Active status")
```

### Checking GSI Status

```python
client = boto3.client("dynamodb", region_name="us-east-1")

response = client.describe_table(TableName="Employees")
for gsi in response["Table"].get("GlobalSecondaryIndexes", []):
    print(f"GSI: {gsi['IndexName']} — Status: {gsi['IndexStatus']}")
# → GSI: department-joinedAt-index — Status: ACTIVE
```

### Querying a GSI (Python)

```python
# Pattern 1: All employees in Engineering
response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=Key("department").eq("Engineering")
)
print(f"Engineering employees: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} joined {emp['joinedAt']}")


# Pattern 2: Engineering employees who joined in 2021 or later
response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=Key("department").eq("Engineering") & Key("joinedAt").gte("2021-01-01")
)
print(f"\nEngineering employees joined 2021+: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — joined {emp['joinedAt']}")


# Pattern 3: Most recently joined in Marketing (ScanIndexForward=False)
response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=Key("department").eq("Marketing"),
    ScanIndexForward=False,   # newest join first
    Limit=2
)
print(f"\nLatest 2 Marketing hires:")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['joinedAt']}")


# Pattern 4: GSI + Filter — Engineering in New York
response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=Key("department").eq("Engineering"),
    FilterExpression=Attr("city").eq("New York")
)
print(f"\nEngineering employees in New York: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['city']} — ${emp['salary']}")
```

### Add a Second GSI — Query by City

```python
# Add another GSI for the city access pattern
client.update_table(
    TableName="Employees",
    AttributeDefinitions=[
        {"AttributeName": "city",       "AttributeType": "S"},
        {"AttributeName": "department", "AttributeType": "S"},
    ],
    GlobalSecondaryIndexUpdates=[
        {
            "Create": {
                "IndexName": "city-department-index",
                "KeySchema": [
                    {"AttributeName": "city",       "KeyType": "HASH"},
                    {"AttributeName": "department", "KeyType": "RANGE"},
                ],
                "Projection": {"ProjectionType": "ALL"},
                "BillingMode": "PAY_PER_REQUEST"
            }
        }
    ]
)
print("✅ Second GSI (city-department-index) creation initiated")
```

```python
# Query: All employees in New York, sorted by department
response = table.query(
    IndexName="city-department-index",
    KeyConditionExpression=Key("city").eq("New York")
)
print("New York employees:")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['department']} — ${emp['salary']}")

# Query: All Engineering employees in New York
response = table.query(
    IndexName="city-department-index",
    KeyConditionExpression=Key("city").eq("New York") & Key("department").eq("Engineering")
)
print(f"\nEngineering in New York: {response['Count']}")
```

---

## 4. GSI vs LSI — When to Use Which

### Decision Flowchart

```
Do you need to query on a DIFFERENT Partition Key?
  │
  ├── YES → Use a GSI
  │         (different PK = global, crosses all partitions)
  │
  └── NO  → You only need a different Sort Key within the same partition
              │
              ├── Is the table already created?
              │     YES → You CANNOT add an LSI → Use a GSI instead
              │     NO  → Use an LSI (cheaper, strongly consistent)
              │
              └── Do you need strongly consistent reads on the index?
                    YES → Use an LSI (only option for strong consistency)
                    NO  → Either works, GSI is more flexible
```

### Side-by-Side Comparison

| Question | LSI | GSI |
|---|---|---|
| Can I add it after table creation? | ❌ No | ✅ Yes |
| Can I use a different Partition Key? | ❌ No | ✅ Yes |
| Strongly consistent reads? | ✅ Yes | ❌ No (eventual only) |
| Capacity model | Shared with table | Independent capacity |
| Storage limit per partition | 10 GB | No limit |
| Can I delete and recreate it? | ❌ No | ✅ Yes |
| Max per table | 5 | 20 |

### Real-World Decision Examples

```
Scenario 1: "Query orders by userId (PK) sorted by totalAmount"
  → Same PK, different SK → LSI candidate
  → Define at table creation: LSI with SK = totalAmount

Scenario 2: "Query all orders by status across all users"
  → Different PK (status) → Must be a GSI
  → GSI: PK = status, SK = orderDate

Scenario 3: "Query employees by department" (table already exists)
  → Different PK, table already exists → Must be a GSI
  → LSI cannot be added retroactively

Scenario 4: "Need strongly consistent reads on a secondary index"
  → Only LSI supports strong consistency on indexes
  → Plan for this at table design time
```

---

## 5. Index Projections — KEYS_ONLY, INCLUDE, ALL

When DynamoDB builds an index, it copies item data into the index. A **Projection** controls **which attributes** get copied — directly affecting index storage cost and query capability.

### Three Projection Types

#### KEYS_ONLY — Smallest & Cheapest

Only the table's primary key (PK + SK) and the index's key attributes are stored in the index.

```python
"Projection": {"ProjectionType": "KEYS_ONLY"}

# Index stores: PK, SK, department, joinedAt (index keys)
# Does NOT store: name, salary, city, etc.

# If your query needs non-projected attributes,
# DynamoDB does a second fetch from the main table → extra cost
```

**Use when:** You only need the keys to identify items, then fetch full details separately.

#### INCLUDE — Selective

Stores index keys plus a specific list of extra attributes you choose.

```python
"Projection": {
    "ProjectionType": "INCLUDE",
    "NonKeyAttributes": ["name", "salary", "city"]
}

# Index stores: PK, SK, department, joinedAt, name, salary, city
# Does NOT store: any other attributes
```

**Use when:** Your queries on this index always need the same specific attributes — you know exactly what you need.

#### ALL — Most Flexible, Most Expensive

Copies all attributes from the base table into the index.

```python
"Projection": {"ProjectionType": "ALL"}

# Index stores: every attribute on the item
# Same as a full copy of the item in the index
```

**Use when:** Your queries need different attributes each time, or you want simplicity at the cost of storage.

### Projection Cost Comparison

```
Table: 1 million employees, each item = 500 bytes

KEYS_ONLY index:  ~50 bytes per item  → ~50 MB index storage
INCLUDE index:    ~150 bytes per item → ~150 MB index storage
ALL index:        ~500 bytes per item → ~500 MB index storage

Storage cost: $0.25/GB/month
  KEYS_ONLY: ~$0.01/month
  ALL:       ~$0.13/month  (13x more expensive)
```

### Fetching from Main Table When Projection is Incomplete

```python
# If your GSI uses KEYS_ONLY, and you need 'salary',
# DynamoDB automatically fetches it from the main table — at extra RCU cost

# To avoid this hidden cost:
# Option 1 → use INCLUDE and add the fields you need
# Option 2 → use ALL (simpler but costs more storage)
# Option 3 → restructure your access pattern to only need projected attributes
```

---

## 6. Sparse Index Pattern

This is one of the most powerful (and underused) DynamoDB patterns.

### What is a Sparse Index?

A GSI only indexes items that **have the GSI key attribute**. Items without that attribute are simply **not included** in the index.

```
Main Table (9 employees):             GSI on 'isManager':
┌──────────────┬─────────┐            ┌──────────────┬───────────┐
│ PK           │isManager│            │ isManager    │ PK        │
├──────────────┼─────────┤            ├──────────────┼───────────┤
│ EMPLOYEE#001 │ true    │ ──────────►│ true         │ EMP#001   │  Alice
│ EMPLOYEE#002 │ (none)  │ ✗ skipped  │ true         │ EMP#003   │  Carol
│ EMPLOYEE#003 │ true    │ ──────────►│ true         │ EMP#005   │  Eve
│ EMPLOYEE#004 │ (none)  │ ✗ skipped  │ true         │ EMP#007   │  Grace
│ EMPLOYEE#005 │ true    │ ──────────►└──────────────┴───────────┘
│ EMPLOYEE#006 │ (none)  │ ✗ skipped   Only 4 of 9 items appear!
│ EMPLOYEE#007 │ true    │ ──────────►
│ EMPLOYEE#008 │ (none)  │ ✗ skipped
│ EMPLOYEE#009 │ (none)  │ ✗ skipped
└──────────────┴─────────┘
```

### Why This Is Powerful

```
Traditional approach (without sparse index):
  → Scan entire table + FilterExpression for isManager = true
  → Reads ALL 9 items, returns 4

Sparse index approach:
  → Query the GSI — only 4 items even exist in the index
  → Reads exactly 4 items, returns 4
  → No wasted RCUs!
```

### Creating a Sparse GSI in AWS Console

1. Go to **Employees** table → **"Indexes"** tab
2. Click **"Create index"**
3. Fill in:
   - **Partition key:** `isManager` → Type: String
   - **Sort key:** `department` → Type: String
   - **Index name:** `managers-index`
   - **Attribute projections:** All
4. Click **"Create index"**

### Creating a Sparse GSI in Python

```python
client.update_table(
    TableName="Employees",
    AttributeDefinitions=[
        {"AttributeName": "isManager",  "AttributeType": "S"},
        {"AttributeName": "department", "AttributeType": "S"},
    ],
    GlobalSecondaryIndexUpdates=[
        {
            "Create": {
                "IndexName": "managers-index",
                "KeySchema": [
                    {"AttributeName": "isManager",  "KeyType": "HASH"},
                    {"AttributeName": "department", "KeyType": "RANGE"},
                ],
                "Projection": {"ProjectionType": "ALL"},
                "BillingMode": "PAY_PER_REQUEST"
            }
        }
    ]
)
print("✅ Sparse GSI (managers-index) creation initiated")
```

### Querying the Sparse Index

```python
# Get ALL managers — only managers exist in this index
response = table.query(
    IndexName="managers-index",
    KeyConditionExpression=Key("isManager").eq("true")   # only 4 items in index
)
print(f"Total managers: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['department']} — ${emp['salary']}")


# Get managers in Engineering only
response = table.query(
    IndexName="managers-index",
    KeyConditionExpression=Key("isManager").eq("true") & Key("department").eq("Engineering")
)
print(f"\nEngineering managers: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — ${emp['salary']}")
```

### Real-World Sparse Index Use Cases

```
Attribute present only on:       Sparse index gives you:
─────────────────────────────────────────────────────────────
isManager = True                 → fast query for all managers
status = "PENDING"               → pending orders only (resolved orders excluded)
expiresAt = <timestamp>          → only items with TTL (ignore permanent ones)
isFeatured = True                → featured products only
reportedAt = <timestamp>         → flagged content only
isPremium = True                 → premium users only
```

---

## 7. Hands-On: Build and Query Indexes

### AWS Console Walkthrough

**Step 1 — Create the GSI:**
1. Go to **Employees** table → **"Indexes"** tab → **"Create index"**
2. PK: `department` (String) · SK: `joinedAt` (String)
3. Index name: `department-joinedAt-index` · Projection: All
4. Create and wait for **Active** status

**Step 2 — Query the GSI in the Console:**
1. Go to **"Explore table items"**
2. Change source from **"Table"** to **"Index: department-joinedAt-index"**
3. Switch to **Query** mode
4. Enter Partition key: `Engineering`
5. Click **Run** — see only Engineering employees, sorted by `joinedAt`
6. Try Sort key condition: `begins_with` → `2021` — see employees who joined in 2021+

### Python — Full Index Demo Script

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from decimal import Decimal
import time

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
client  = boto3.client("dynamodb", region_name="us-east-1")
table   = dynamodb.Table("Employees")

def log(msg): print(f"\n{'─'*55}\n{msg}")


# ── STEP 1: Check active indexes ────────────────────────
log("STEP 1 — List active indexes on Employees table")

desc = client.describe_table(TableName="Employees")
for gsi in desc["Table"].get("GlobalSecondaryIndexes", []):
    print(f"  GSI: {gsi['IndexName']} — {gsi['IndexStatus']}")
    print(f"       Keys: {[k['AttributeName'] for k in gsi['KeySchema']]}")


# ── STEP 2: GSI Query — all employees in Engineering ────
log("STEP 2 — GSI Query: All Engineering employees (sorted by joinedAt)")

response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=Key("department").eq("Engineering"),
    ScanIndexForward=True
)
print(f"Engineering employees: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']:<8} joined {emp['joinedAt']}  salary=${emp['salary']}")


# ── STEP 3: GSI + Sort Key range ────────────────────────
log("STEP 3 — GSI: Engineering employees who joined 2021 or later")

response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=
        Key("department").eq("Engineering") & Key("joinedAt").gte("2021-01-01")
)
print(f"Joined 2021+: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['joinedAt']}")


# ── STEP 4: GSI + Filter Expression ─────────────────────
log("STEP 4 — GSI + Filter: Engineering employees in New York")

response = table.query(
    IndexName="department-joinedAt-index",
    KeyConditionExpression=Key("department").eq("Engineering"),
    FilterExpression=Attr("city").eq("New York")
)
print(f"Scanned: {response['ScannedCount']} | Matched: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['city']} — ${emp['salary']}")


# ── STEP 5: City GSI ─────────────────────────────────────
log("STEP 5 — City GSI: All employees in London")

response = table.query(
    IndexName="city-department-index",
    KeyConditionExpression=Key("city").eq("London")
)
print(f"London employees: {response['Count']}")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['department']}")


# ── STEP 6: Sparse Index — Managers only ─────────────────
log("STEP 6 — Sparse GSI: Get all managers (only managers are in this index)")

response = table.query(
    IndexName="managers-index",
    KeyConditionExpression=Key("isManager").eq("true")
)
print(f"Total managers in index: {response['Count']}  (non-managers not in index at all)")
for emp in response["Items"]:
    print(f"  {emp['name']} — {emp['department']} — ${emp['salary']}")


# ── STEP 7: Sparse Index vs Scan comparison ──────────────
log("STEP 7 — Cost comparison: Sparse GSI vs Scan for managers")

# Method A: Scan + Filter (expensive — reads ALL items)
scan_response = table.scan(
    FilterExpression=Attr("isManager").eq(True)
)
print(f"Scan method:   ScannedCount={scan_response['ScannedCount']}  Count={scan_response['Count']}")

# Method B: Sparse GSI Query (cheap — only managers in index)
gsi_response = table.query(
    IndexName="managers-index",
    KeyConditionExpression=Key("isManager").eq("true")
)
print(f"GSI method:    ScannedCount={gsi_response['ScannedCount']}  Count={gsi_response['Count']}")
print(f"\n  Scan read {scan_response['ScannedCount']} items to find {scan_response['Count']} managers")
print(f"  GSI  read {gsi_response['ScannedCount']} items to find {gsi_response['Count']} managers")
print(f"  → GSI is {scan_response['ScannedCount'] // max(gsi_response['ScannedCount'],1)}x more efficient!")


print("\n🎉 Index demo complete!")
```

---

## Section Summary

| Concept | Key Takeaway |
|---|---|
| **Why Indexes** | Unlock Query on non-primary-key attributes · avoid full-table Scans |
| **LSI** | Same PK, different SK · must define at table creation · supports strong consistency |
| **GSI** | Any PK + any SK · add/delete anytime · eventually consistent only |
| **GSI vs LSI** | Default to GSI for flexibility · use LSI only when strong consistency is required |
| **KEYS_ONLY** | Cheapest · stores only key attributes · fetches from main table if more needed |
| **INCLUDE** | Selective · store exactly the attributes your queries need |
| **ALL** | Most flexible · full item copy in index · highest storage cost |
| **Sparse Index** | Items without the GSI key are excluded · query only the subset you care about |
| **Sparse Use Cases** | Managers, pending items, premium users, featured content, flagged records |
| **Index Limit** | 5 LSIs · 20 GSIs per table |
| **GSI Consistency** | Always eventually consistent · plan your app around this |

---

*YouTube Reference · DynamoDB Series · Section 05 of 08*

---
---

# Section 06 — Advanced Features

> 🎯 **Goal:** Go beyond basic CRUD — master Streams, Transactions, TTL, DAX, Global Tables, and Backups. These are the features that make DynamoDB production-ready at scale.

---

## Table of Contents

1. [DynamoDB Streams](#1-dynamodb-streams)
2. [Transactions — TransactWrite & TransactGet](#2-transactions--transactwrite--transactget)
3. [TTL — Time To Live](#3-ttl--time-to-live)
4. [DynamoDB Accelerator (DAX)](#4-dynamodb-accelerator-dax)
5. [Global Tables](#5-global-tables)
6. [Point-in-Time Recovery (PITR) & Backups](#6-point-in-time-recovery-pitr--backups)
7. [Hands-On: Advanced Features in Action](#7-hands-on-advanced-features-in-action)

---

## Setup — Tables Used in This Section

We'll use three tables throughout this section:

| Table | Purpose |
|---|---|
| `BankAccounts` | Transactions demo — transfer money between accounts |
| `Sessions` | TTL demo — auto-expiring user sessions |
| `Inventory` | Streams demo — track stock change events |

**Create all three tables in AWS Console:**

For each table:
1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Set PK: `PK` (String) · SK: `SK` (String) · Capacity: **On-demand**

**Python client setup:**

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from botocore.exceptions import ClientError
from decimal import Decimal
from datetime import datetime, timezone
import time

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
client   = boto3.client("dynamodb",   region_name="us-east-1")

bank_table      = dynamodb.Table("BankAccounts")
sessions_table  = dynamodb.Table("Sessions")
inventory_table = dynamodb.Table("Inventory")
```

---

## 1. DynamoDB Streams

### What Are Streams?

DynamoDB Streams is a **change data capture (CDC)** feature. Every time an item is created, updated, or deleted, DynamoDB writes a record of that change to a **stream**. You can then process those events in near-real-time.

```
DynamoDB Table          Stream                  Consumer
┌─────────────┐        ┌──────────────────┐    ┌─────────────────┐
│  put_item() │──────► │ INSERT event     │───►│ Lambda Function │
│  update()   │──────► │ MODIFY event     │───►│ (processes each │
│  delete()   │──────► │ REMOVE event     │───►│  change)        │
└─────────────┘        └──────────────────┘    └─────────────────┘
```

### Stream View Types

When you enable Streams, you choose what data each event record contains:

| View Type | What the Record Contains |
|---|---|
| `KEYS_ONLY` | Only the PK and SK of the changed item |
| `NEW_IMAGE` | The item after the change |
| `OLD_IMAGE` | The item before the change |
| `NEW_AND_OLD_IMAGES` | Both before and after — most useful |

### Enable Streams in AWS Console

1. Go to **Inventory** table → **"Exports and streams"** tab
2. Scroll to **"DynamoDB stream details"** → Click **"Enable"**
3. Select **"New and old images"** (`NEW_AND_OLD_IMAGES`)
4. Click **"Enable stream"**

### Enable Streams in Python

```python
client.update_table(
    TableName="Inventory",
    StreamSpecification={
        "StreamEnabled": True,
        "StreamViewType": "NEW_AND_OLD_IMAGES"
    }
)
print("✅ Streams enabled on Inventory table")

# Get the stream ARN (needed for Lambda trigger)
response = client.describe_table(TableName="Inventory")
stream_arn = response["Table"]["LatestStreamArn"]
print(f"Stream ARN: {stream_arn}")
```

### Real-World Stream Use Cases

```
Use Case                    What the Lambda Does
──────────────────────────────────────────────────────────────────────
Inventory change            → send low-stock alert when stock < 10
Order status update         → send email/SMS notification to customer
User profile change         → sync to Elasticsearch for search
New signup                  → trigger welcome email workflow
Item deletion               → write audit log to S3
Price change                → invalidate cache / update search index
```

### Processing Stream Events in Lambda (Python Handler)

```python
# Lambda function that processes DynamoDB Stream events
def lambda_handler(event, context):
    for record in event["Records"]:
        event_name = record["eventName"]  # INSERT, MODIFY, REMOVE

        # Deserialize DynamoDB JSON format
        new_image = record.get("dynamodb", {}).get("NewImage", {})
        old_image = record.get("dynamodb", {}).get("OldImage", {})

        if event_name == "INSERT":
            item_pk = new_image.get("PK", {}).get("S", "")
            print(f"✅ New item created: {item_pk}")

        elif event_name == "MODIFY":
            old_stock = int(old_image.get("stock", {}).get("N", 0))
            new_stock = int(new_image.get("stock", {}).get("N", 0))
            item_pk   = new_image.get("PK", {}).get("S", "")

            print(f"📦 Stock changed for {item_pk}: {old_stock} → {new_stock}")

            # Trigger alert if stock drops below threshold
            if new_stock < 10 and old_stock >= 10:
                print(f"🚨 LOW STOCK ALERT: {item_pk} has only {new_stock} units left!")

        elif event_name == "REMOVE":
            item_pk = old_image.get("PK", {}).get("S", "")
            print(f"🗑️ Item deleted: {item_pk}")

    return {"statusCode": 200}
```

### Attach Lambda Trigger in AWS Console

1. Go to **Inventory** table → **"Exports and streams"** tab
2. Scroll to **"DynamoDB stream details"** → Click **"Create trigger"**
3. Choose your Lambda function → Set **Batch size:** 10
4. Click **"Create trigger"**

> 💡 **Teaching Point:** Streams retain records for **24 hours**. If your Lambda is down for more than 24 hours, you will lose events. Design your consumers to be fast and reliable.

---

## 2. Transactions — TransactWrite & TransactGet

### What Are Transactions?

DynamoDB Transactions let you perform **multiple reads or writes atomically** — either ALL succeed or ALL fail. No partial updates.

```
Without transactions:                With TransactWrite:
  Step 1: debit account A   ✅        All 3 steps succeed together ✅
  Step 2: credit account B  ✅        OR
  Step 3: write audit log   ❌ FAILS  All 3 steps are rolled back  ❌
  → Account A debited but B           → Money never leaves account A
    never received the money!
```

### TransactWrite — Atomic Multi-Item Write

Supports up to **100 operations** across up to **100 different items** (even across different tables).

**Supported operations inside a transaction:**
- `Put` — insert or replace an item
- `Update` — partial update
- `Delete` — remove an item
- `ConditionCheck` — assert a condition without writing

### Real-World Example: Bank Transfer

```python
def transfer_money(from_account_id, to_account_id, amount):
    """
    Transfer money between two accounts atomically.
    Either both accounts are updated, or neither is.
    """
    amount = Decimal(str(amount))

    try:
        dynamodb.meta.client.transact_write(
            TransactItems=[
                # 1. Debit the sender — only if they have enough balance
                {
                    "Update": {
                        "TableName": "BankAccounts",
                        "Key": {
                            "PK": {"S": f"ACCOUNT#{from_account_id}"},
                            "SK": {"S": "BALANCE"}
                        },
                        "UpdateExpression": "ADD balance :debit",
                        "ConditionExpression": "balance >= :amount",  # guard!
                        "ExpressionAttributeValues": {
                            ":debit":  {"N": str(-amount)},
                            ":amount": {"N": str(amount)}
                        }
                    }
                },
                # 2. Credit the receiver
                {
                    "Update": {
                        "TableName": "BankAccounts",
                        "Key": {
                            "PK": {"S": f"ACCOUNT#{to_account_id}"},
                            "SK": {"S": "BALANCE"}
                        },
                        "UpdateExpression": "ADD balance :credit",
                        "ExpressionAttributeValues": {
                            ":credit": {"N": str(amount)}
                        }
                    }
                },
                # 3. Write an audit log entry
                {
                    "Put": {
                        "TableName": "BankAccounts",
                        "Item": {
                            "PK": {"S": f"ACCOUNT#{from_account_id}"},
                            "SK": {"S": f"TX#{datetime.utcnow().isoformat()}"},
                            "type":      {"S": "DEBIT"},
                            "amount":    {"N": str(amount)},
                            "toAccount": {"S": to_account_id},
                            "timestamp": {"S": datetime.utcnow().isoformat()}
                        }
                    }
                }
            ]
        )
        print(f"✅ Transferred ${amount} from {from_account_id} to {to_account_id}")

    except ClientError as e:
        code = e.response["Error"]["Code"]
        if code == "TransactionCanceledException":
            reasons = e.response.get("CancellationReasons", [])
            print(f"❌ Transaction failed: {reasons}")
            print("   Likely cause: insufficient balance or account not found")
        else:
            raise
```

### TransactGet — Atomic Multi-Item Read

Read multiple items with a **consistent snapshot** — all items are read at the same point in time.

```python
def get_account_snapshot(account_ids):
    """Read multiple account balances atomically"""
    response = dynamodb.meta.client.transact_get(
        TransactItems=[
            {
                "Get": {
                    "TableName": "BankAccounts",
                    "Key": {
                        "PK": {"S": f"ACCOUNT#{acc_id}"},
                        "SK": {"S": "BALANCE"}
                    }
                }
            }
            for acc_id in account_ids
        ]
    )

    print("Account snapshot (consistent read):")
    for result in response["Responses"]:
        if result.get("Item"):
            item = result["Item"]
            print(f"  Account {item['PK']['S']} → Balance: ${item['balance']['N']}")

get_account_snapshot(["acc_001", "acc_002", "acc_003"])
```

### Transaction Costs & Limits

```
Cost:
  TransactWrite → 2x WCU per item (double the normal cost)
  TransactGet   → 2x RCU per item (double the normal cost)

Limits:
  Max 100 items per transaction
  Max 4 MB total data per transaction
  All items must be in the same AWS region
  Cannot mix transactions with batch operations
```

> ⚠️ **Teaching Point:** Transactions are expensive (2x cost) and have a performance overhead. Only use them when you genuinely need atomicity across multiple items. For single-item operations, use Condition Expressions instead — they're atomic and cheaper.

### When to Use Transactions

```
✅ Use transactions for:
   - Money transfers (debit + credit must both succeed)
   - Inventory reservation (reserve stock + create order atomically)
   - Multi-table updates that must stay consistent
   - "Compare and swap" across multiple items

❌ Don't use transactions for:
   - Single-item updates (use UpdateItem + ConditionExpression)
   - High-throughput hot paths (2x cost adds up fast)
   - Operations where eventual consistency is acceptable
```

---

## 3. TTL — Time To Live

### What Is TTL?

TTL lets you define an attribute on items that holds a **Unix timestamp**. When the current time passes that timestamp, DynamoDB **automatically deletes the item** — for free, with no extra cost.

```
Item created:    ttl = current_time + 7 days
After 7 days:    DynamoDB deletes the item automatically
Your bill:       $0 extra for the deletion
```

### Unix Timestamp Explained

```python
import time
from datetime import datetime, timedelta, timezone

now = int(time.time())
print(f"Current Unix timestamp: {now}")

# Calculate TTL values
in_1_hour  = now + (60 * 60)
in_24_hrs  = now + (60 * 60 * 24)
in_7_days  = now + (60 * 60 * 24 * 7)
in_30_days = now + (60 * 60 * 24 * 30)

print(f"Expires in 1 hour:  {in_1_hour}")
print(f"Expires in 24 hrs:  {in_24_hrs}")
print(f"Expires in 7 days:  {in_7_days}")
print(f"Expires in 30 days: {in_30_days}")
```

### Enable TTL in AWS Console

1. Go to **Sessions** table → **"Additional settings"** tab
2. Scroll to **"Time to live (TTL)"** → Click **"Enable"**
3. TTL attribute name: `ttl`
4. Click **"Enable TTL"**

### Enable TTL in Python

```python
client.update_time_to_live(
    TableName="Sessions",
    TimeToLiveSpecification={
        "Enabled": True,
        "AttributeName": "ttl"   # the attribute DynamoDB will check
    }
)
print("✅ TTL enabled on Sessions table — attribute: 'ttl'")
```

### Writing Items with TTL

```python
import time

def create_session(user_id, session_token, expires_in_hours=24):
    """Create a user session that auto-expires"""
    ttl_timestamp = int(time.time()) + (expires_in_hours * 3600)

    sessions_table.put_item(
        Item={
            "PK":          f"SESSION#{session_token}",
            "SK":          "METADATA",
            "userId":      user_id,
            "sessionToken": session_token,
            "createdAt":   datetime.utcnow().isoformat(),
            "ttl":         ttl_timestamp,   # DynamoDB will auto-delete when expired
            "ipAddress":   "192.168.1.1",
            "userAgent":   "Mozilla/5.0"
        }
    )
    print(f"✅ Session created for {user_id} — expires in {expires_in_hours} hours")
    print(f"   TTL timestamp: {ttl_timestamp} ({datetime.fromtimestamp(ttl_timestamp).isoformat()})")

# Create sessions with different expiry times
create_session("user_001", "tok_abc123", expires_in_hours=24)     # 24-hour session
create_session("user_002", "tok_def456", expires_in_hours=1)      # 1-hour session
create_session("user_003", "tok_ghi789", expires_in_hours=168)    # 7-day "remember me"
```

### TTL Behaviour — Important Details

```
⏰ Deletion timing:
   DynamoDB deletes expired items within 48 hours of expiry
   (usually within minutes, but no hard guarantee)
   Expired-but-not-yet-deleted items CAN still be returned by reads!

🔍 Filtering out stale items in reads:
   Always filter in your app if exact expiry matters:

response = sessions_table.get_item(
    Key={"PK": "SESSION#tok_abc123", "SK": "METADATA"}
)
item = response.get("Item")
if item:
    # Check if the item is logically expired (even if not deleted yet)
    if int(time.time()) > item.get("ttl", 0):
        print("Session expired")
    else:
        print("Session valid:", item["userId"])

💰 Cost: TTL deletions are FREE — no WCU consumed
📡 Streams: TTL deletions DO appear in DynamoDB Streams
             (eventName = "REMOVE", userIdentity.type = "Service")
```

### Common TTL Use Cases

```
Use Case              Attribute    Expiry
──────────────────────────────────────────────────────────
User sessions         ttl          24 hours or 7 days
Password reset tokens ttl          15 minutes
OTP / verification    ttl          10 minutes
Cart abandonment      ttl          7 days
Temporary feature flag ttl         Until feature launch date
IoT sensor readings   ttl          30 days
Audit logs            ttl          90 days (compliance period)
Rate limit counters   ttl          1 minute (per-window reset)
```

---

## 4. DynamoDB Accelerator (DAX)

### What Is DAX?

DAX is a **fully managed, in-memory caching layer** for DynamoDB. It sits between your application and DynamoDB and serves reads directly from memory — reducing read latency from milliseconds to **microseconds**.

```
Without DAX:                     With DAX:
App → DynamoDB                   App → DAX (cache hit)  → microseconds
      ~1-10ms                         → DynamoDB (miss) → ~1ms, then cached
```

### How DAX Works

```
1. App requests item
2. DAX checks its in-memory cache
   ├── Cache HIT  → return item immediately (~microseconds)
   └── Cache MISS → fetch from DynamoDB → cache it → return to app

3. On write (put/update/delete):
   → Write goes to DynamoDB first
   → DAX invalidates its cached copy
   → Next read fetches fresh data
```

### DAX Cluster Setup in AWS Console

1. Go to **DynamoDB** → left menu → **"DAX"** → **"Clusters"**
2. Click **"Create cluster"**
3. Fill in:
   - **Cluster name:** `my-dax-cluster`
   - **Node type:** `dax.r4.large` (start small for dev)
   - **Cluster size:** 1 node (dev) or 3 nodes (production for HA)
   - **IAM role:** create or select a role with DynamoDB access
4. Click **"Create"** — takes ~10 minutes

> ⚠️ **DAX costs money even when idle** — it runs EC2 instances. Stop or delete clusters when not needed in dev/test.

### Using DAX in Python

```python
# Install: pip install amazon-dax-client

import amazondax
import boto3

# Replace DynamoDB endpoint with DAX endpoint
dax_endpoint = "my-dax-cluster.abc123.dax-clusters.us-east-1.amazonaws.com"

# DAX client is a drop-in replacement for boto3 DynamoDB resource
dax_client = amazondax.AmazonDaxClient.resource(
    endpoint_url=f"dax://{dax_endpoint}",
    region_name="us-east-1"
)

# Use exactly like a normal DynamoDB table
table = dax_client.Table("Products")

# First read — cache MISS, fetches from DynamoDB (~1ms)
import time
start = time.time()
response = table.get_item(Key={"PK": "PRODUCT#001", "SK": "DETAILS"})
print(f"First read (cache miss):  {(time.time()-start)*1000:.2f}ms")

# Second read — cache HIT, served from memory (~microseconds)
start = time.time()
response = table.get_item(Key={"PK": "PRODUCT#001", "SK": "DETAILS"})
print(f"Second read (cache hit):  {(time.time()-start)*1000:.3f}ms")
```

### When to Use DAX — and When NOT To

```
✅ Use DAX when:
   - Same items read repeatedly (hot keys)
   - Read-heavy workloads (10:1 read/write ratio or more)
   - Need microsecond latency (games, real-time dashboards)
   - Want to reduce DynamoDB read costs at massive scale

❌ Do NOT use DAX when:
   - You need strongly consistent reads (DAX only caches eventually consistent)
   - Write-heavy workloads (cache invalidated constantly — no benefit)
   - Each request reads unique data (cache never warms up)
   - Queries and Scans (DAX only caches GetItem and BatchGetItem)
   - Your table already has low traffic (DAX EC2 cost > savings)
```

### DAX vs ElastiCache

```
DAX:
  ✅ DynamoDB-specific, zero code changes needed
  ✅ Managed entirely by AWS
  ❌ Only works with DynamoDB
  ❌ No query/scan caching

ElastiCache (Redis):
  ✅ Works with any database
  ✅ Supports query result caching
  ✅ More control over caching strategy
  ❌ Requires manual cache invalidation logic
  ❌ More code to write
```

---

## 5. Global Tables

### What Are Global Tables?

Global Tables provide **multi-region, active-active replication** for DynamoDB. Your table exists simultaneously in multiple AWS regions, and you can read and write to any region. DynamoDB replicates changes across all regions automatically.

```
                    ┌──────────────────────┐
                    │   Global Table       │
          ┌────────►│   us-east-1 (NYC)    │◄────────┐
          │         └──────────────────────┘         │
          │                   ▲ ▼ auto-replicate      │
          │         ┌──────────────────────┐          │
          ├────────►│   eu-west-1 (London) │◄─────────┤
          │         └──────────────────────┘          │
          │                   ▲ ▼ auto-replicate       │
          │         ┌──────────────────────┐          │
          └────────►│   ap-south-1 (Mumbai)│◄─────────┘
                    └──────────────────────┘

App in New York  → reads/writes us-east-1  (low latency)
App in London    → reads/writes eu-west-1  (low latency)
App in Mumbai    → reads/writes ap-south-1 (low latency)
Changes replicate across all regions in < 1 second typically
```

### Enable Global Tables in AWS Console

1. Go to your table → **"Global Tables"** tab
2. Click **"Create replica"**
3. Select a destination region (e.g. `eu-west-1`)
4. Click **"Create replica"** — takes a few minutes
5. Repeat for additional regions

> ⚠️ **Requirement:** The table must use **On-Demand** capacity or **Provisioned with Auto Scaling** to enable Global Tables.

### Enable Global Tables in Python

```python
client.create_global_table(
    GlobalTableName="Products",
    ReplicationGroup=[
        {"RegionName": "us-east-1"},
        {"RegionName": "eu-west-1"},
        {"RegionName": "ap-south-1"},
    ]
)
print("✅ Global Table created across 3 regions")
```

### Reading from the Nearest Region

```python
# Each region connects to its local replica for low latency
us_table = boto3.resource("dynamodb", region_name="us-east-1").Table("Products")
eu_table = boto3.resource("dynamodb", region_name="eu-west-1").Table("Products")

# Write in US — automatically replicated to EU and Asia
us_table.put_item(Item={"PK": "PRODUCT#001", "SK": "DETAILS", "name": "Keyboard"})

# Read in EU — eventually gets the same data (typically < 1 second lag)
import time
time.sleep(2)
response = eu_table.get_item(Key={"PK": "PRODUCT#001", "SK": "DETAILS"})
print("Read from EU:", response.get("Item", {}).get("name"))
```

### Conflict Resolution

What happens if two regions write to the same item at the same millisecond?

```
DynamoDB uses "Last Writer Wins" (LWW):
  - Each write has a timestamp
  - The write with the LATEST timestamp wins
  - The other write is discarded silently

How to avoid conflicts:
  ✅ Design your app so only ONE region owns each item
  ✅ Use partition keys that include the region name
     e.g. PK = "US#PRODUCT#001" vs "EU#PRODUCT#001"
  ✅ For counters, avoid concurrent cross-region increments
```

### Global Tables Cost

```
Regular table write:  1x WCU
Global Table write:   1x WCU per replica region

Example: Write to a 3-region Global Table
  → 1 write costs 3 WCUs total (1 per region)
  → 3x more expensive than a single-region table
```

---

## 6. Point-in-Time Recovery (PITR) & Backups

### Point-in-Time Recovery (PITR)

PITR continuously backs up your table data. You can restore your table to **any second within the last 35 days**.

```
Timeline:
  ──────────────────────────────────────────────────────►
  35 days ago          Oops! Bad deploy     Now
                              ↑
                    Restore to 1 minute before this
```

### Enable PITR in AWS Console

1. Go to your table → **"Additional settings"** tab
2. Scroll to **"Point-in-time recovery (PITR)"**
3. Click **"Edit"** → Toggle **"Enable PITR"** → Save

### Enable PITR in Python

```python
client.update_continuous_backups(
    TableName="Products",
    PointInTimeRecoverySpecification={
        "PointInTimeRecoveryEnabled": True
    }
)
print("✅ PITR enabled — 35-day rolling backup window active")
```

### Restore from PITR (Python)

```python
from datetime import datetime, timedelta, timezone

# Restore to 2 hours ago — creates a NEW table, does not overwrite existing
restore_time = datetime.now(timezone.utc) - timedelta(hours=2)

client.restore_table_to_point_in_time(
    SourceTableName="Products",
    TargetTableName="Products-restored-2hrs-ago",   # new table name
    RestoreDateTime=restore_time,
    BillingModeOverride="PAY_PER_REQUEST"
)
print(f"✅ Restore initiated → Products-restored-2hrs-ago")
print(f"   Restoring to: {restore_time.isoformat()}")
print("   ⏳ Wait for table status to become ACTIVE before reading")
```

> ⚠️ **Teaching Point:** PITR restores to a **NEW table** — it never overwrites your existing table. After restoring, you verify the data and then update your app's config to point to the new table (or copy data back).

### On-Demand Backups

Unlike PITR (continuous), on-demand backups are **manual snapshots** you trigger at any time. They persist until you explicitly delete them (no 35-day limit).

```python
# Create a manual backup before a risky migration
response = client.create_backup(
    TableName="Products",
    BackupName=f"pre-migration-backup-{datetime.utcnow().strftime('%Y%m%d-%H%M%S')}"
)
backup_arn = response["BackupDetails"]["BackupArn"]
print(f"✅ Backup created: {backup_arn}")

# List all backups for a table
response = client.list_backups(TableName="Products")
for backup in response["BackupSummaries"]:
    print(f"  {backup['BackupName']} — {backup['BackupStatus']} — {backup['BackupCreationDateTime']}")

# Restore from a specific on-demand backup
client.restore_table_from_backup(
    TargetTableName="Products-from-backup",
    BackupArn=backup_arn
)
print("✅ Restore from backup initiated")
```

### PITR vs On-Demand Backup Comparison

| Feature | PITR | On-Demand Backup |
|---|---|---|
| Granularity | Any second in last 35 days | Exact snapshot moment |
| Retention | 35 days (rolling) | Forever (until you delete) |
| Cost | ~$0.20/GB/month | ~$0.10/GB/month |
| Use When | Accidental deletes, bad deploys | Pre-migration, compliance, archival |
| Restore Target | New table only | New table only |
| Cross-region restore | ✅ Yes | ✅ Yes |

---

## 7. Hands-On: Advanced Features in Action

### AWS Console Checklist

Before running the Python scripts, enable these features in the console:

```
☐ Inventory table   → Exports and streams → Enable Streams (NEW_AND_OLD_IMAGES)
☐ Sessions table    → Additional settings → Enable TTL (attribute name: ttl)
☐ BankAccounts table → Additional settings → Enable PITR
```

### Full Advanced Features Demo Script

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from botocore.exceptions import ClientError
from decimal import Decimal
from datetime import datetime, timezone, timedelta
import time

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
client   = boto3.client("dynamodb",   region_name="us-east-1")

bank_table      = dynamodb.Table("BankAccounts")
sessions_table  = dynamodb.Table("Sessions")
inventory_table = dynamodb.Table("Inventory")

def log(msg): print(f"\n{'─'*55}\n{msg}")


# ── DEMO 1: TTL — Auto-Expiring Sessions ─────────────────
log("DEMO 1 — TTL: Creating sessions with auto-expiry")

def create_session(user_id, token, hours):
    ttl = int(time.time()) + (hours * 3600)
    sessions_table.put_item(Item={
        "PK":    f"SESSION#{token}",
        "SK":    "METADATA",
        "userId": user_id,
        "ttl":   ttl,
        "createdAt": datetime.utcnow().isoformat()
    })
    expiry = datetime.fromtimestamp(ttl).strftime("%Y-%m-%d %H:%M:%S")
    print(f"  ✅ {user_id} session → expires at {expiry} (TTL={ttl})")

create_session("user_001", "tok_abc", 24)     # normal session
create_session("user_002", "tok_def", 1)      # short-lived
create_session("user_003", "tok_ghi", 168)    # 7-day remember-me

# Create an already-expired session (TTL in the past)
past_ttl = int(time.time()) - 3600   # 1 hour ago
sessions_table.put_item(Item={
    "PK": "SESSION#tok_expired", "SK": "METADATA",
    "userId": "user_004", "ttl": past_ttl,
    "createdAt": datetime.utcnow().isoformat()
})
print(f"  ⚠️  Expired session written (ttl in the past) — DynamoDB will clean up soon")

# Always filter stale items in your app code
response = sessions_table.get_item(Key={"PK": "SESSION#tok_expired", "SK": "METADATA"})
item = response.get("Item")
if item:
    if int(time.time()) > item.get("ttl", 0):
        print("  App-level check: Session is expired (not yet deleted by DynamoDB)")
    else:
        print("  Session is valid")


# ── DEMO 2: Transactions — Bank Transfer ──────────────────
log("DEMO 2 — Transactions: Atomic bank transfer")

# Seed accounts
for acc_id, balance in [("acc_001", 1000), ("acc_002", 500)]:
    bank_table.put_item(Item={
        "PK": f"ACCOUNT#{acc_id}", "SK": "BALANCE",
        "accountId": acc_id,
        "balance": Decimal(str(balance)),
        "owner": f"User {acc_id[-3:]}"
    })
print("  ✅ Accounts seeded — acc_001: $1000, acc_002: $500")

def get_balance(acc_id):
    r = bank_table.get_item(Key={"PK": f"ACCOUNT#{acc_id}", "SK": "BALANCE"})
    return r["Item"]["balance"] if r.get("Item") else None

def transfer(from_id, to_id, amount):
    amount = Decimal(str(amount))
    try:
        dynamodb.meta.client.transact_write(
            TransactItems=[
                {
                    "Update": {
                        "TableName": "BankAccounts",
                        "Key": {"PK": {"S": f"ACCOUNT#{from_id}"}, "SK": {"S": "BALANCE"}},
                        "UpdateExpression": "ADD balance :d",
                        "ConditionExpression": "balance >= :amt",
                        "ExpressionAttributeValues": {
                            ":d":   {"N": str(-amount)},
                            ":amt": {"N": str(amount)}
                        }
                    }
                },
                {
                    "Update": {
                        "TableName": "BankAccounts",
                        "Key": {"PK": {"S": f"ACCOUNT#{to_id}"}, "SK": {"S": "BALANCE"}},
                        "UpdateExpression": "ADD balance :c",
                        "ExpressionAttributeValues": {":c": {"N": str(amount)}}
                    }
                }
            ]
        )
        print(f"  ✅ Transferred ${amount}: {from_id} → {to_id}")
        print(f"     {from_id} balance: ${get_balance(from_id)}")
        print(f"     {to_id} balance:   ${get_balance(to_id)}")
    except ClientError as e:
        if e.response["Error"]["Code"] == "TransactionCanceledException":
            print(f"  ❌ Transfer failed — insufficient funds or account missing")
        else:
            raise

transfer("acc_001", "acc_002", 200)    # ✅ should succeed
transfer("acc_002", "acc_001", 9999)   # ❌ should fail — insufficient funds


# ── DEMO 3: Streams — Enable and Verify ──────────────────
log("DEMO 3 — Streams: Enable and write items to trigger events")

# Enable streams
try:
    client.update_table(
        TableName="Inventory",
        StreamSpecification={"StreamEnabled": True, "StreamViewType": "NEW_AND_OLD_IMAGES"}
    )
    print("  ✅ Streams enabled on Inventory table")
except ClientError as e:
    if "already" in str(e).lower() or "ValidationException" in str(e):
        print("  ℹ️  Streams already enabled")
    else:
        raise

# Describe stream
desc = client.describe_table(TableName="Inventory")
stream_arn = desc["Table"].get("LatestStreamArn", "Not yet active")
print(f"  Stream ARN: {stream_arn}")

# Write items — each triggers a stream event
inventory_table.put_item(Item={
    "PK": "ITEM#widget_001", "SK": "STOCK",
    "name": "Blue Widget", "stock": 100
})
print("  ✅ INSERT event triggered — check Streams in console")

inventory_table.update_item(
    Key={"PK": "ITEM#widget_001", "SK": "STOCK"},
    UpdateExpression="SET stock = :s",
    ExpressionAttributeValues={":s": 8}
)
print("  ✅ MODIFY event triggered (stock dropped to 8 — below threshold!)")

inventory_table.delete_item(Key={"PK": "ITEM#widget_001", "SK": "STOCK"})
print("  ✅ REMOVE event triggered")
print("\n  👉 In the AWS Console: Inventory table → Exports and streams")
print("     → View stream → See INSERT, MODIFY, REMOVE records")


# ── DEMO 4: PITR — Enable and Check Status ───────────────
log("DEMO 4 — PITR: Enable and verify backup status")

client.update_continuous_backups(
    TableName="BankAccounts",
    PointInTimeRecoverySpecification={"PointInTimeRecoveryEnabled": True}
)

# Check status
response = client.describe_continuous_backups(TableName="BankAccounts")
pitr = response["ContinuousBackupsDescription"]["PointInTimeRecoveryDescription"]
print(f"  PITR Status:       {pitr['PointInTimeRecoveryStatus']}")
print(f"  Earliest restore:  {pitr.get('EarliestRestorableDateTime', 'pending...')}")
print(f"  Latest restore:    {pitr.get('LatestRestorableDateTime',   'pending...')}")
print(f"\n  ✅ BankAccounts is now protected — restore to any second in last 35 days")


print("\n\n🎉 Advanced Features demo complete!")
print("   Review in AWS Console:")
print("   → Sessions table:    Additional settings → TTL enabled")
print("   → BankAccounts:      Additional settings → PITR enabled")
print("   → Inventory table:   Exports and streams → Stream active")
```

---

## Section Summary

| Feature | Key Takeaway |
|---|---|
| **Streams** | CDC on every write · INSERT / MODIFY / REMOVE events · 24-hour retention |
| **Stream View Types** | `NEW_AND_OLD_IMAGES` is most useful · choose based on what your consumer needs |
| **Stream + Lambda** | Trigger Lambda on data changes · event-driven architecture |
| **TransactWrite** | Up to 100 ops atomically · all succeed or all roll back · 2x WCU cost |
| **TransactGet** | Consistent snapshot of multiple items · 2x RCU cost |
| **Transaction Limits** | 100 items · 4 MB · same region only · no batch mixing |
| **TTL** | Free auto-deletion · Unix timestamp attribute · up to 48hr delay |
| **TTL Tip** | Filter stale items in app code — DynamoDB may not have deleted yet |
| **DAX** | In-memory cache · microsecond reads · eventually consistent only |
| **DAX vs ElastiCache** | DAX = zero code change, DynamoDB only · ElastiCache = flexible, manual |
| **Global Tables** | Active-active multi-region · last-writer-wins · 1 WCU per replica |
| **PITR** | 35-day rolling restore window · restores to a NEW table · ~$0.20/GB/month |
| **On-Demand Backup** | Manual snapshot · no expiry · use before risky changes |

---

*YouTube Reference · DynamoDB Series · Section 06 of 08*

---
---

# Section 07 — Data Modeling Patterns

> 🎯 **Goal:** Learn how to design DynamoDB tables the right way — starting from access patterns, building single-table designs, and mastering the most important modeling patterns used in production systems.

---

## Table of Contents

1. [Think Access Patterns First](#1-think-access-patterns-first)
2. [Single-Table Design](#2-single-table-design)
3. [Adjacency List Pattern](#3-adjacency-list-pattern)
4. [Hierarchical Data Pattern](#4-hierarchical-data-pattern)
5. [One-to-Many Relationships](#5-one-to-many-relationships)
6. [Write Sharding for Hot Partitions](#6-write-sharding-for-hot-partitions)
7. [Hands-On: E-Commerce Single-Table Design](#7-hands-on-e-commerce-single-table-design)

---

## 1. Think Access Patterns First

### The #1 Rule of DynamoDB Design

> **In SQL, you design your schema first, then write queries.**
> **In DynamoDB, you design your queries first, then build your schema around them.**

This is the most important mindset shift when moving to DynamoDB. Your table structure is determined entirely by how your application reads data.

### The Access Pattern Workflow

```
Step 1: List ALL access patterns your app needs
         ↓
Step 2: For each pattern — what is the PK? what is the SK?
         ↓
Step 3: Which patterns need a GSI?
         ↓
Step 4: Design the table keys and indexes
         ↓
Step 5: Model your data to fit that design
```

### Real Example — E-Commerce App

Before writing a single line of code, list every query the app needs:

```
Access Patterns:
  AP-01  Get a user profile by userId
  AP-02  Get all orders for a user
  AP-03  Get a single order by orderId
  AP-04  Get all items in an order
  AP-05  Get all products in a category
  AP-06  Get a product by productId
  AP-07  Get all reviews for a product
  AP-08  Get all orders with status = PENDING (admin view)
  AP-09  Get orders for a user in a date range
  AP-10  Get the top 5 most recent orders for a user
```

### Mapping Access Patterns to Keys

| AP | Access Pattern | PK | SK | Index? |
|---|---|---|---|---|
| AP-01 | Get user by userId | `USER#<id>` | `PROFILE` | — |
| AP-02 | All orders for a user | `USER#<id>` | `begins_with(ORDER#)` | — |
| AP-03 | Single order | `ORDER#<id>` | `METADATA` | — |
| AP-04 | All items in an order | `ORDER#<id>` | `begins_with(ITEM#)` | — |
| AP-05 | Products in a category | `CATEGORY#<name>` | `begins_with(PRODUCT#)` | GSI |
| AP-06 | Get product by id | `PRODUCT#<id>` | `DETAILS` | — |
| AP-07 | Reviews for a product | `PRODUCT#<id>` | `begins_with(REVIEW#)` | — |
| AP-08 | Orders by status | `STATUS#PENDING` | `begins_with(ORDER#)` | GSI |
| AP-09 | User orders in date range | `USER#<id>` | `between(ORDER#<date1>, ORDER#<date2>)` | — |
| AP-10 | Latest N orders for user | `USER#<id>` | `begins_with(ORDER#)` + ScanIndexForward=False | — |

> 💡 **Teaching Point:** Notice how AP-02, AP-09, and AP-10 all use the SAME PK/SK structure. One well-designed key handles multiple access patterns — that's the power of DynamoDB design.

---

## 2. Single-Table Design

### What Is Single-Table Design?

Single-Table Design (STD) means storing **multiple entity types** (Users, Orders, Products, Reviews) in **one DynamoDB table** — rather than one table per entity like in SQL.

### Why Single-Table Design?

```
SQL approach (one table per entity):
  users table    → JOIN → orders table → JOIN → order_items table
  3 network round-trips minimum to load a user's order with its items

Single-Table Design:
  One Query to get user + their orders + all order items
  1 network round-trip. Always.
```

### The Generic Key Pattern

Use `PK` and `SK` as generic names, then prefix values to distinguish entity types:

```
Entity       PK                   SK
──────────────────────────────────────────────────────────
User         USER#u_001           PROFILE
User order   USER#u_001           ORDER#2024-01-15#o_001
Order        ORDER#o_001          METADATA
Order item   ORDER#o_001          ITEM#p_001
Product      PRODUCT#p_001        DETAILS
Review       PRODUCT#p_001        REVIEW#2024-01-10#u_001
```

### Visualising Single-Table Layout

```
PK               SK                        Entity Type
────────────────────────────────────────────────────────────────
USER#u_001       PROFILE                   User profile
USER#u_001       ORDER#2024-01-10#o_001    User's order ref
USER#u_001       ORDER#2024-01-15#o_002    User's order ref
ORDER#o_001      METADATA                  Order details
ORDER#o_001      ITEM#p_001                Order line item
ORDER#o_001      ITEM#p_002                Order line item
PRODUCT#p_001    DETAILS                   Product details
PRODUCT#p_001    REVIEW#2024-01-10#u_001   Product review
PRODUCT#p_001    REVIEW#2024-01-12#u_002   Product review
```

### Building the Single-Table Schema in Python

```python
import boto3
from decimal import Decimal
from datetime import datetime

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("EcommerceApp")   # one table for everything

# ── Write a User ──────────────────────────────────────────
table.put_item(Item={
    "PK":        "USER#u_001",
    "SK":        "PROFILE",
    "entityType": "USER",           # good practice — tag entity type
    "userId":    "u_001",
    "name":      "Alice Johnson",
    "email":     "alice@example.com",
    "city":      "New York",
    "createdAt": "2024-01-01T09:00:00Z",
})

# ── Write an Order (two places: ORDER partition + USER partition) ──
order_id   = "o_001"
order_date = "2024-01-15"
order_sk   = f"ORDER#{order_date}#{order_id}"

# Main order record (queryable by orderId directly)
table.put_item(Item={
    "PK":        f"ORDER#{order_id}",
    "SK":        "METADATA",
    "entityType": "ORDER",
    "orderId":   order_id,
    "userId":    "u_001",
    "status":    "PENDING",
    "totalUSD":  Decimal("149.98"),
    "orderDate": order_date,
})

# Order reference on the User partition (queryable by userId)
table.put_item(Item={
    "PK":        "USER#u_001",
    "SK":        order_sk,
    "entityType": "ORDER_REF",
    "orderId":   order_id,
    "status":    "PENDING",
    "totalUSD":  Decimal("149.98"),
    "orderDate": order_date,
})

# ── Write Order Line Items ─────────────────────────────────
for product_id, name, price, qty in [
    ("p_001", "Wireless Mouse",    Decimal("29.99"), 1),
    ("p_002", "Mechanical Keyboard", Decimal("89.99"), 1),
    ("p_003", "USB-C Hub",         Decimal("30.00"), 1),
]:
    table.put_item(Item={
        "PK":        f"ORDER#{order_id}",
        "SK":        f"ITEM#{product_id}",
        "entityType": "ORDER_ITEM",
        "productId": product_id,
        "name":      name,
        "priceUSD":  price,
        "quantity":  qty,
    })

# ── Write a Product ───────────────────────────────────────
table.put_item(Item={
    "PK":        "PRODUCT#p_001",
    "SK":        "DETAILS",
    "entityType": "PRODUCT",
    "productId": "p_001",
    "name":      "Wireless Mouse",
    "category":  "Electronics",
    "priceUSD":  Decimal("29.99"),
    "stock":     150,
})

print("✅ Single-table seed data written")
```

### Querying the Single Table

```python
from boto3.dynamodb.conditions import Key, Attr

# AP-01: Get user profile (GetItem — O(1))
response = table.get_item(Key={"PK": "USER#u_001", "SK": "PROFILE"})
user = response.get("Item")
print(f"User: {user['name']} — {user['email']}")


# AP-02: Get all orders for a user (Query on USER partition)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001") & Key("SK").begins_with("ORDER#")
)
print(f"\nAll orders for Alice: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['SK']} → ${item['totalUSD']} ({item['status']})")


# AP-04: Get all items in an order (Query on ORDER partition)
response = table.query(
    KeyConditionExpression=Key("PK").eq("ORDER#o_001") & Key("SK").begins_with("ITEM#")
)
print(f"\nItems in order o_001:")
for item in response["Items"]:
    print(f"  {item['name']} × {item['quantity']} — ${item['priceUSD']}")


# AP-10: Get latest 3 orders for a user (newest first)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001") & Key("SK").begins_with("ORDER#"),
    ScanIndexForward=False,
    Limit=3
)
print(f"\nLatest 3 orders for Alice:")
for item in response["Items"]:
    print(f"  {item['SK']} → ${item['totalUSD']}")


# AP-09: User orders in a date range (between)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001") & Key("SK").between(
        "ORDER#2024-01-01",
        "ORDER#2024-01-31#zzz"
    )
)
print(f"\nAlice's January orders: {response['Count']}")
```

---

## 3. Adjacency List Pattern

### What Is the Adjacency List Pattern?

The Adjacency List pattern models **many-to-many relationships** in a single table. It's perfect for scenarios like:
- Students enrolled in many courses / courses with many students
- Users following many other users / users with many followers
- Products in many orders / orders containing many products

### The Core Idea

```
For a many-to-many relationship between A and B:

  PK = A#<id>      SK = B#<id>   → "A is related to B"
  PK = B#<id>      SK = A#<id>   → "B is related to A" (inverted)

Both directions stored in the same table.
```

### Real Example: Students & Courses

```
Relationship: Students enroll in Courses. Courses have many Students.

Access Patterns:
  ✅ Get all courses a student is enrolled in
  ✅ Get all students enrolled in a course
  ✅ Check if a specific student is in a specific course
```

```python
# Model: Student enrollments
# PK = STUDENT#<id>, SK = COURSE#<id>  → student's enrolled courses
# PK = COURSE#<id>,  SK = STUDENT#<id> → course's enrolled students

# Enroll a student in a course (write BOTH directions)
def enroll_student(student_id, course_id, course_name, student_name, enrolled_date):
    with table.batch_writer() as batch:
        # Direction 1: from the student's perspective
        batch.put_item(Item={
            "PK":          f"STUDENT#{student_id}",
            "SK":          f"COURSE#{course_id}",
            "entityType":  "ENROLLMENT",
            "studentId":   student_id,
            "courseId":    course_id,
            "courseName":  course_name,
            "enrolledAt":  enrolled_date,
            "grade":       None,
        })
        # Direction 2: from the course's perspective
        batch.put_item(Item={
            "PK":          f"COURSE#{course_id}",
            "SK":          f"STUDENT#{student_id}",
            "entityType":  "ENROLLMENT",
            "studentId":   student_id,
            "studentName": student_name,
            "courseId":    course_id,
            "enrolledAt":  enrolled_date,
        })
    print(f"  ✅ {student_name} enrolled in {course_name}")

# Seed enrollments
enroll_student("s_001", "c_python", "Python Bootcamp", "Alice",   "2024-01-10")
enroll_student("s_001", "c_aws",    "AWS Fundamentals", "Alice",   "2024-01-10")
enroll_student("s_002", "c_python", "Python Bootcamp", "Bob",     "2024-01-12")
enroll_student("s_003", "c_python", "Python Bootcamp", "Carol",   "2024-01-15")
enroll_student("s_002", "c_aws",    "AWS Fundamentals", "Bob",    "2024-01-12")

# Query 1: All courses Alice is enrolled in
response = table.query(
    KeyConditionExpression=Key("PK").eq("STUDENT#s_001") & Key("SK").begins_with("COURSE#")
)
print(f"\nAlice's courses: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['courseName']} (enrolled {item['enrolledAt']})")

# Query 2: All students in Python Bootcamp
response = table.query(
    KeyConditionExpression=Key("PK").eq("COURSE#c_python") & Key("SK").begins_with("STUDENT#")
)
print(f"\nStudents in Python Bootcamp: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['studentName']} (enrolled {item['enrolledAt']})")

# Query 3: Check if Bob is in AWS Fundamentals (GetItem — O(1))
response = table.get_item(
    Key={"PK": "STUDENT#s_002", "SK": "COURSE#c_aws"}
)
print(f"\nBob in AWS Fundamentals? {'Yes' if response.get('Item') else 'No'}")
```

---

## 4. Hierarchical Data Pattern

### What Is the Hierarchical Pattern?

This pattern models **tree-like or parent-child structures** using Sort Key prefixes to represent depth in the hierarchy.

```
Organisation:
  Company
    └── Department
          └── Team
                └── Employee

Sort Key prefix strategy:
  SK = "DEPT#engineering"
  SK = "DEPT#engineering#TEAM#backend"
  SK = "DEPT#engineering#TEAM#backend#EMP#e_001"
```

### Real Example: Geographic Hierarchy

**Access Patterns:**
- Get all countries
- Get all cities in a country
- Get all offices in a city
- Get all employees in an office
- Get everything under a country (one query!)

```python
# Hierarchy: Country → City → Office → Employee
# PK = ORG#company_001
# SK encodes the depth:
#   COUNTRY#US
#   COUNTRY#US#CITY#new_york
#   COUNTRY#US#CITY#new_york#OFFICE#hq
#   COUNTRY#US#CITY#new_york#OFFICE#hq#EMP#e_001

org_pk = "ORG#company_001"

def add_location(country, city=None, office=None, emp_id=None, data={}):
    sk_parts = [f"COUNTRY#{country}"]
    if city:    sk_parts.append(f"CITY#{city}")
    if office:  sk_parts.append(f"OFFICE#{office}")
    if emp_id:  sk_parts.append(f"EMP#{emp_id}")
    sk = "#".join(sk_parts)

    table.put_item(Item={"PK": org_pk, "SK": sk, **data})
    print(f"  ✅ Added: {sk}")

# Build the hierarchy
add_location("US",   data={"name": "United States", "entityType": "COUNTRY"})
add_location("US", "new_york",  data={"name": "New York",  "entityType": "CITY"})
add_location("US", "london",    data={"name": "London",    "entityType": "CITY"})
add_location("US", "new_york", "hq",     data={"name": "HQ Office",   "entityType": "OFFICE", "floors": 10})
add_location("US", "new_york", "hq", "e_001", data={"name": "Alice", "role": "Engineer", "entityType": "EMPLOYEE"})
add_location("US", "new_york", "hq", "e_002", data={"name": "Bob",   "role": "Manager",  "entityType": "EMPLOYEE"})
add_location("US", "london",   "lon_office", data={"name": "London Office", "entityType": "OFFICE", "floors": 5})
add_location("US", "london",   "lon_office", "e_003", data={"name": "Carol", "role": "Designer", "entityType": "EMPLOYEE"})

# Query 1: Everything under the US (entire subtree — one query!)
response = table.query(
    KeyConditionExpression=Key("PK").eq(org_pk) & Key("SK").begins_with("COUNTRY#US")
)
print(f"\nAll US nodes: {response['Count']}")
for item in response["Items"]:
    depth = item["SK"].count("#") // 2
    indent = "  " * depth
    print(f"  {indent}{item['SK'].split('#')[-1]} → {item.get('name', '')}")

# Query 2: Only cities in the US
response = table.query(
    KeyConditionExpression=Key("PK").eq(org_pk) & Key("SK").begins_with("COUNTRY#US#CITY#"),
    FilterExpression=Attr("entityType").eq("CITY")
)
print(f"\nUS Cities: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['name']}")

# Query 3: Only employees in New York HQ
response = table.query(
    KeyConditionExpression=Key("PK").eq(org_pk) & Key("SK").begins_with("COUNTRY#US#CITY#new_york#OFFICE#hq#EMP#")
)
print(f"\nNYC HQ Employees: {response['Count']}")
for item in response["Items"]:
    print(f"  {item['name']} — {item['role']}")
```

---

## 5. One-to-Many Relationships

### The Three Approaches

When one entity has many related entities (e.g. one User has many Orders), you have three options in DynamoDB:

```
Option A: Embed (denormalise into one item)
Option B: Separate items in the same partition
Option C: Duplicate data across partitions
```

### Option A: Embedding (for small, stable lists)

Store the related data directly inside the parent item as a List or Map attribute.

```python
# User with embedded address list (small, rarely changes)
table.put_item(Item={
    "PK":    "USER#u_001",
    "SK":    "PROFILE",
    "name":  "Alice",
    "email": "alice@example.com",
    # Embedded list — fine when < 10-20 items and updated infrequently
    "addresses": [
        {"type": "home",    "street": "123 Main St",    "city": "New York"},
        {"type": "billing", "street": "456 Office Ave", "city": "New York"},
    ],
    "paymentMethods": [
        {"type": "visa",       "last4": "4242"},
        {"type": "mastercard", "last4": "5555"},
    ]
})
```

**When to embed:**
```
✅ List is small (< 20 items) and bounded
✅ List is always read together with the parent
✅ List items are rarely updated independently
✅ Total item stays under 400 KB

❌ Do NOT embed when:
   List can grow unboundedly (orders, events, messages)
   Items need to be queried or filtered individually
   Items are frequently updated independently
```

### Option B: Separate Items in the Same Partition (most common)

Store child items with the parent's PK but different SKs. This is the standard DynamoDB one-to-many pattern.

```python
# User (parent)
table.put_item(Item={
    "PK": "USER#u_001", "SK": "PROFILE",
    "name": "Alice", "email": "alice@example.com"
})

# Addresses (children — same PK, different SK prefix)
for addr_id, addr_type, street, city in [
    ("a_001", "home",    "123 Main St",    "New York"),
    ("a_002", "billing", "456 Office Ave", "New York"),
    ("a_003", "work",    "789 Corp Blvd",  "Boston"),
]:
    table.put_item(Item={
        "PK":      "USER#u_001",
        "SK":      f"ADDRESS#{addr_id}",
        "type":    addr_type,
        "street":  street,
        "city":    city,
    })

# Fetch user + all addresses in ONE query
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001")
)
profile   = next((i for i in response["Items"] if i["SK"] == "PROFILE"), None)
addresses = [i for i in response["Items"] if i["SK"].startswith("ADDRESS#")]

print(f"User: {profile['name']}")
print(f"Addresses ({len(addresses)}):")
for addr in addresses:
    print(f"  {addr['type']}: {addr['street']}, {addr['city']}")
```

### Option C: Data Duplication (for cross-partition access)

Sometimes you need the same data accessible from two different PKs. The solution is to write it twice — once under each access pattern.

```python
# A product review needs to be accessible:
#   AP-A: "Get all reviews FOR a product" → PK = PRODUCT#p_001
#   AP-B: "Get all reviews BY a user"     → PK = USER#u_001

review = {
    "reviewId":  "r_001",
    "productId": "p_001",
    "userId":    "u_001",
    "rating":    5,
    "comment":   "Excellent product, very fast delivery.",
    "createdAt": "2024-01-20T14:30:00Z",
}

with table.batch_writer() as batch:
    # Copy 1 — under the product (AP-A)
    batch.put_item(Item={
        "PK": f"PRODUCT#{review['productId']}",
        "SK": f"REVIEW#{review['createdAt']}#{review['userId']}",
        **review
    })
    # Copy 2 — under the user (AP-B)
    batch.put_item(Item={
        "PK": f"USER#{review['userId']}",
        "SK": f"REVIEW#{review['createdAt']}#{review['productId']}",
        **review
    })

# Fetch all reviews for a product (AP-A)
response = table.query(
    KeyConditionExpression=Key("PK").eq("PRODUCT#p_001") & Key("SK").begins_with("REVIEW#")
)
print(f"Product reviews: {response['Count']}")

# Fetch all reviews by a user (AP-B)
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001") & Key("SK").begins_with("REVIEW#")
)
print(f"User's reviews: {response['Count']}")
```

> ⚠️ **Teaching Point:** Duplication means you must update **both copies** when the review changes. Use a Transaction or Streams-based fan-out to keep them in sync. This is a deliberate tradeoff — speed and scalability over normalization.

---

## 6. Write Sharding for Hot Partitions

### The Hot Partition Problem

If many users write to the same partition simultaneously, that partition becomes a bottleneck — even if your total capacity is fine.

```
Bad Example: Global counter
  PK = "GLOBAL_COUNTER"  ← every write hits this ONE partition
  
  DynamoDB limit: 1,000 WCU per partition
  Your app: 5,000 writes/sec → 80% throttled!
  Total WCU: 5,000 WCU provisioned → capacity is fine overall
  Problem: It's all going to ONE partition
```

### The Sharding Solution

Spread writes across multiple partitions by adding a random shard suffix to the PK. Then aggregate (scatter-gather) when reading.

```python
import random

SHARD_COUNT = 10   # spread writes across 10 partitions

# Write: pick a random shard
def increment_counter(counter_name):
    shard = random.randint(0, SHARD_COUNT - 1)
    shard_pk = f"{counter_name}#SHARD#{shard:02d}"

    table.update_item(
        Key={"PK": shard_pk, "SK": "COUNT"},
        UpdateExpression="ADD #cnt :one",
        ExpressionAttributeNames={"#cnt": "count"},
        ExpressionAttributeValues={":one": 1},
    )
    print(f"  ✅ Incremented shard {shard:02d} of {counter_name}")

# Read: scatter-gather across all shards
def get_total_count(counter_name):
    total = 0
    # Read all shards in parallel using BatchGetItem
    keys = [
        {"PK": f"{counter_name}#SHARD#{i:02d}", "SK": "COUNT"}
        for i in range(SHARD_COUNT)
    ]

    response = dynamodb.meta.client.batch_get_item(
        RequestItems={
            "EcommerceApp": {"Keys": [
                {"PK": {"S": k["PK"]}, "SK": {"S": k["SK"]}}
                for k in keys
            ]}
        }
    )

    for item in response["Responses"].get("EcommerceApp", []):
        total += int(item.get("count", {}).get("N", 0))

    return total

# Simulate 20 page views hitting random shards
counter_name = "PAGE_VIEWS#home"
for _ in range(20):
    increment_counter(counter_name)

total = get_total_count(counter_name)
print(f"\nTotal page views: {total}")
```

### Time-Based Sharding

For time-series data (logs, events, metrics), shard by time bucket to avoid all writes hitting the current-minute partition:

```python
from datetime import datetime

def write_event(event_type, user_id, data):
    # Shard by combining event type + current minute bucket + random suffix
    now = datetime.utcnow()
    minute_bucket = now.strftime("%Y-%m-%dT%H:%M")       # e.g. "2024-01-15T14:30"
    shard_id = random.randint(0, 4)                        # 5 shards per minute

    table.put_item(Item={
        "PK":        f"EVENT#{event_type}#{minute_bucket}#SHARD#{shard_id}",
        "SK":        f"{now.isoformat()}#{user_id}",
        "eventType": event_type,
        "userId":    user_id,
        "timestamp": now.isoformat(),
        **data
    })

# Write events — spread across 5 shards within each minute
for i in range(10):
    write_event("PAGE_VIEW", f"user_{i}", {"page": "/home", "referrer": "google"})

print("✅ 10 events written across sharded partitions")
```

### Sharding Decision Guide

```
Do NOT shard when:
  ✅ Your PK is already high-cardinality (UUID, userId, productId)
  ✅ Writes are spread naturally across many PKs
  ✅ No single PK receives > 1,000 WCU/sec

DO shard when:
  ✅ Global counters or aggregates (page views, likes, downloads)
  ✅ Status-based PKs with high write volume (STATUS#ACTIVE)
  ✅ Time-based PKs with many concurrent writers (DATE#2024-01-15)
  ✅ Celebrity/hot-item problem (one product getting 10K writes/sec)
```

---

## 7. Hands-On: E-Commerce Single-Table Design

### AWS Console — Create the Table

1. Go to [https://console.aws.amazon.com/dynamodb](https://console.aws.amazon.com/dynamodb)
2. Click **"Create table"**
3. Table name: `EcommerceApp` · PK: `PK` (String) · SK: `SK` (String)
4. Settings → Customize → Capacity: **On-demand**
5. Add a GSI:
   - **Partition key:** `GSI1PK` (String) · **Sort key:** `GSI1SK` (String)
   - **Index name:** `GSI1` · Projection: **All**
6. Click **"Create table"**

### The Complete E-Commerce Data Model

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from decimal import Decimal
from datetime import datetime
import random

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table("EcommerceApp")

def log(msg): print(f"\n{'─'*55}\n{msg}")


# ── SEED: Users ──────────────────────────────────────────
log("Seeding Users")

users = [
    ("u_001", "Alice Johnson", "alice@example.com", "New York"),
    ("u_002", "Bob Smith",     "bob@example.com",   "London"),
    ("u_003", "Carol Lee",     "carol@example.com", "Berlin"),
]
for uid, name, email, city in users:
    table.put_item(Item={
        "PK":         f"USER#{uid}",
        "SK":         "PROFILE",
        "entityType": "USER",
        "userId":     uid,
        "name":       name,
        "email":      email,
        "city":       city,
        # GSI1 — query all users by city
        "GSI1PK":     f"CITY#{city}",
        "GSI1SK":     f"USER#{uid}",
    })
    print(f"  ✅ User: {name}")


# ── SEED: Products ────────────────────────────────────────
log("Seeding Products")

products = [
    ("p_001", "Wireless Mouse",      "Electronics", Decimal("29.99"), 150),
    ("p_002", "Mechanical Keyboard", "Electronics", Decimal("89.99"),  75),
    ("p_003", "Python Book",         "Books",        Decimal("39.99"), 200),
    ("p_004", "AWS Cert Guide",      "Books",        Decimal("49.99"), 120),
]
for pid, name, category, price, stock in products:
    table.put_item(Item={
        "PK":         f"PRODUCT#{pid}",
        "SK":         "DETAILS",
        "entityType": "PRODUCT",
        "productId":  pid,
        "name":       name,
        "category":   category,
        "priceUSD":   price,
        "stock":      stock,
        # GSI1 — query all products by category
        "GSI1PK":     f"CATEGORY#{category}",
        "GSI1SK":     f"PRODUCT#{pid}",
    })
    print(f"  ✅ Product: {name}")


# ── SEED: Orders ──────────────────────────────────────────
log("Seeding Orders")

orders_data = [
    ("o_001", "u_001", "2024-01-10", "DELIVERED", [("p_001", 1), ("p_002", 1)]),
    ("o_002", "u_001", "2024-02-05", "SHIPPED",   [("p_003", 2)]),
    ("o_003", "u_002", "2024-01-20", "PENDING",   [("p_001", 1), ("p_004", 1)]),
]

for oid, uid, date, status, items in orders_data:
    total = sum(
        next(p[3] for p in products if p[0] == pid) * qty
        for pid, qty in items
    )

    # Main order record
    table.put_item(Item={
        "PK":         f"ORDER#{oid}",
        "SK":         "METADATA",
        "entityType": "ORDER",
        "orderId":    oid,
        "userId":     uid,
        "status":     status,
        "totalUSD":   total,
        "orderDate":  date,
        # GSI1 — query all orders by status (admin view)
        "GSI1PK":     f"STATUS#{status}",
        "GSI1SK":     f"ORDER#{date}#{oid}",
    })

    # Order ref on user partition
    table.put_item(Item={
        "PK":         f"USER#{uid}",
        "SK":         f"ORDER#{date}#{oid}",
        "entityType": "ORDER_REF",
        "orderId":    oid,
        "status":     status,
        "totalUSD":   total,
        "orderDate":  date,
    })

    # Line items
    for pid, qty in items:
        product = next(p for p in products if p[0] == pid)
        table.put_item(Item={
            "PK":         f"ORDER#{oid}",
            "SK":         f"ITEM#{pid}",
            "entityType": "ORDER_ITEM",
            "productId":  pid,
            "name":       product[1],
            "priceUSD":   product[3],
            "quantity":   qty,
        })

    print(f"  ✅ Order {oid} for {uid} — ${total} ({status})")


# ── ACCESS PATTERNS ───────────────────────────────────────
log("AP-01: Get user profile")
r = table.get_item(Key={"PK": "USER#u_001", "SK": "PROFILE"})
print(f"  {r['Item']['name']} — {r['Item']['city']}")


log("AP-02: All orders for a user (sorted by date)")
r = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001") & Key("SK").begins_with("ORDER#"),
    ScanIndexForward=False
)
for item in r["Items"]:
    print(f"  {item['orderId']} → ${item['totalUSD']} ({item['status']})")


log("AP-04: All items in order o_001")
r = table.query(
    KeyConditionExpression=Key("PK").eq("ORDER#o_001") & Key("SK").begins_with("ITEM#")
)
for item in r["Items"]:
    print(f"  {item['name']} × {item['quantity']} @ ${item['priceUSD']}")


log("AP-05: All products in Electronics category (GSI1)")
r = table.query(
    IndexName="GSI1",
    KeyConditionExpression=Key("GSI1PK").eq("CATEGORY#Electronics")
)
for item in r["Items"]:
    print(f"  {item['name']} — ${item['priceUSD']}")


log("AP-08: All PENDING orders (admin view via GSI1)")
r = table.query(
    IndexName="GSI1",
    KeyConditionExpression=Key("GSI1PK").eq("STATUS#PENDING")
)
print(f"  Pending orders: {r['Count']}")
for item in r["Items"]:
    print(f"  {item['orderId']} — ${item['totalUSD']}")


log("AP-09: Alice's orders in January 2024")
r = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001") & Key("SK").between(
        "ORDER#2024-01-01", "ORDER#2024-01-31#zzz"
    )
)
print(f"  January orders: {r['Count']}")
for item in r["Items"]:
    print(f"  {item['SK']} → ${item['totalUSD']}")


print("\n\n🎉 Single-Table Design demo complete!")
print("   All 10 access patterns answered with Query/GetItem — zero Scans!")
```

---

## Section Summary

| Concept | Key Takeaway |
|---|---|
| **Access Patterns First** | List ALL queries before designing the schema — DynamoDB is query-driven |
| **Generic PK/SK names** | Use `PK` and `SK` with prefixed values to support multiple entity types |
| **Single-Table Design** | One table for all entities · one Query to fetch related data · fewer round trips |
| **entityType attribute** | Tag every item with its type — makes filtering and debugging much easier |
| **GSI1PK / GSI1SK** | Standard convention for the first GSI in single-table design |
| **Adjacency List** | Many-to-many via bidirectional writes · same table, two PK directions |
| **Hierarchical Pattern** | Parent-child trees via Sort Key prefixes · `begins_with` fetches subtrees |
| **Embedding** | Good for small, stable, always-read-together child data (< 20 items) |
| **Separate Items** | Standard one-to-many: same PK + different SK prefix per child item |
| **Data Duplication** | Write same data under multiple PKs for multiple access patterns · worth the storage cost |
| **Write Sharding** | Add random shard suffix to hot PKs · scatter-gather on read · solves 1,000 WCU/partition limit |
| **Time-Based Sharding** | Bucket by minute + random suffix for high-volume time-series writes |

---

*YouTube Reference · DynamoDB Series · Section 07 of 08*

---
---

# Section 08 — Security, Monitoring & Production

> 🎯 **Goal:** Make your DynamoDB table production-ready — lock it down with IAM, encrypt it, monitor it with CloudWatch, handle errors gracefully, and keep your costs under control.

---

## Table of Contents

1. [IAM Policies for DynamoDB](#1-iam-policies-for-dynamodb)
2. [Encryption at Rest & In Transit](#2-encryption-at-rest--in-transit)
3. [VPC Endpoints](#3-vpc-endpoints)
4. [CloudWatch Metrics & Alarms](#4-cloudwatch-metrics--alarms)
5. [Error Handling & Retries](#5-error-handling--retries)
6. [Cost Optimization Tips](#6-cost-optimization-tips)
7. [Hands-On: Production Hardening Checklist](#7-hands-on-production-hardening-checklist)

---

## Setup — Python Client

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr
from botocore.exceptions import ClientError
from botocore.config import Config
import json
import time

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
client   = boto3.client("dynamodb",   region_name="us-east-1")
iam      = boto3.client("iam",        region_name="us-east-1")
cw       = boto3.client("cloudwatch", region_name="us-east-1")

table = dynamodb.Table("EcommerceApp")
```

---

## 1. IAM Policies for DynamoDB

### How IAM Controls DynamoDB Access

Every API call to DynamoDB is authenticated and authorised via **IAM**. You control exactly which principals (users, roles, Lambda functions) can do what — at the table level, action level, or even item level.

```
IAM Principal  →  IAM Policy  →  DynamoDB Action  →  Table / Item
(Lambda, EC2)     (Allow/Deny)   (GetItem, PutItem)  (which table, which PK)
```

### Principle of Least Privilege

> Always grant the **minimum permissions** a service needs — nothing more.

```
❌ Bad — gives full DynamoDB access to everything:
{
  "Effect": "Allow",
  "Action": "dynamodb:*",
  "Resource": "*"
}

✅ Good — read-only on one specific table:
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:Query"],
  "Resource": "arn:aws:dynamodb:us-east-1:123456789:table/EcommerceApp"
}
```

### Common IAM Policy Examples

#### Read-Only Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DynamoDBReadOnly",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:BatchGetItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:DescribeTable"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp",
        "arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp/index/*"
      ]
    }
  ]
}
```

#### Read-Write Policy (Application Role)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DynamoDBReadWrite",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:BatchGetItem",
        "dynamodb:BatchWriteItem",
        "dynamodb:Query",
        "dynamodb:ConditionCheckItem",
        "dynamodb:DescribeTable"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp",
        "arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp/index/*"
      ]
    }
  ]
}
```

#### Fine-Grained Access Control — Item-Level Security

You can restrict access so a user can **only read/write their own items** — e.g. a mobile app user can only touch items where `PK = USER#<their-own-id>`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ItemLevelSecurity",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:Query"],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp",
      "Condition": {
        "ForAllValues:StringEquals": {
          "dynamodb:LeadingKeys": ["USER#${cognito-identity.amazonaws.com:sub}"]
        }
      }
    }
  ]
}
```

> 💡 **Teaching Point:** `dynamodb:LeadingKeys` restricts which Partition Keys the caller can access. Combined with Cognito Identity Pools, each authenticated user can only access their own data — enforced by IAM, not your application code.

### Creating an IAM Policy and Role in Python

```python
# Create a read-only policy for DynamoDB
policy_document = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem",
                "dynamodb:Query",
                "dynamodb:BatchGetItem",
                "dynamodb:DescribeTable"
            ],
            "Resource": [
                f"arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp",
                f"arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp/index/*"
            ]
        }
    ]
}

try:
    response = iam.create_policy(
        PolicyName="EcommerceApp-DynamoDB-ReadOnly",
        PolicyDocument=json.dumps(policy_document),
        Description="Read-only access to EcommerceApp DynamoDB table"
    )
    policy_arn = response["Policy"]["Arn"]
    print(f"✅ Policy created: {policy_arn}")
except ClientError as e:
    if e.response["Error"]["Code"] == "EntityAlreadyExists":
        print("ℹ️  Policy already exists")
    else:
        raise
```

### IAM Roles for AWS Services

```python
# Trust policy — allows Lambda to assume this role
trust_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {"Service": "lambda.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }
    ]
}

try:
    response = iam.create_role(
        RoleName="EcommerceApp-Lambda-Role",
        AssumeRolePolicyDocument=json.dumps(trust_policy),
        Description="Lambda execution role for EcommerceApp"
    )
    role_arn = response["Role"]["Arn"]
    print(f"✅ Role created: {role_arn}")

    # Attach the DynamoDB policy to the role
    iam.attach_role_policy(
        RoleName="EcommerceApp-Lambda-Role",
        PolicyArn="arn:aws:iam::aws:policy/AmazonDynamoDBReadOnlyAccess"
    )
    print("✅ DynamoDB read-only policy attached to Lambda role")
except ClientError as e:
    if e.response["Error"]["Code"] == "EntityAlreadyExists":
        print("ℹ️  Role already exists")
    else:
        raise
```

### Set Up IAM in AWS Console

1. Go to **IAM** → **Policies** → **"Create policy"**
2. Switch to **JSON** tab → paste the policy document above
3. Click **Next** → Name: `EcommerceApp-DynamoDB-ReadOnly`
4. Click **"Create policy"**
5. Go to **Roles** → **"Create role"** → **AWS service** → **Lambda**
6. Attach your new policy → Name: `EcommerceApp-Lambda-Role`
7. Click **"Create role"**

---

## 2. Encryption at Rest & In Transit

### Encryption at Rest

All DynamoDB data is **encrypted at rest by default** — you cannot disable it. The question is only **which key manages the encryption**.

| Key Type | Who Manages It | Cost | Use When |
|---|---|---|---|
| AWS Owned Key (default) | AWS | Free | Most applications |
| AWS Managed Key (aws/dynamodb) | AWS (via KMS) | KMS API charges | Audit requirements |
| Customer Managed Key (CMK) | You | KMS + API charges | Full key control, compliance |

### Set Encryption Key in AWS Console

1. Go to your table → **"Additional settings"** tab
2. Scroll to **"Encryption at rest"** → Click **"Manage encryption"**
3. Choose:
   - **"Owned by Amazon DynamoDB"** — default, free
   - **"AWS managed key"** — uses `aws/dynamodb` KMS key
   - **"Stored in your account"** — use your own CMK
4. Save changes

### Set Encryption Key in Python

```python
# Option 1: AWS Owned Key (default — no extra configuration needed)
# This is the default when you create a table

# Option 2: AWS Managed Key
client.update_table(
    TableName="EcommerceApp",
    SSESpecification={
        "Enabled": True,
        "SSEType": "KMS",
        "KMSMasterKeyId": "alias/aws/dynamodb"   # AWS managed key
    }
)
print("✅ Encryption updated to AWS Managed KMS key")

# Option 3: Customer Managed Key (CMK)
# First create a KMS key, then use its ARN:
# client.update_table(
#     TableName="EcommerceApp",
#     SSESpecification={
#         "Enabled": True,
#         "SSEType": "KMS",
#         "KMSMasterKeyId": "arn:aws:kms:us-east-1:123456789012:key/your-key-id"
#     }
# )
```

### Check Current Encryption Status

```python
response = client.describe_table(TableName="EcommerceApp")
sse = response["Table"].get("SSEDescription", {})
print(f"Encryption Status:  {sse.get('Status', 'ENABLED (AWS Owned)')}")
print(f"SSE Type:           {sse.get('SSEType', 'AES256 (AWS Owned)')}")
print(f"KMS Key ARN:        {sse.get('KMSMasterKeyArn', 'N/A (AWS Owned Key)')}")
```

### Encryption in Transit

All communication between your application and DynamoDB is **encrypted with TLS (HTTPS) by default**. The AWS SDK enforces this automatically — there is nothing to configure.

```python
# The boto3 SDK always uses HTTPS — you can verify:
import boto3
session = boto3.Session()
config = session._session.get_config_variable("ca_bundle")
print("TLS enforced by default — all DynamoDB traffic is HTTPS")

# NEVER do this in production — disables TLS:
# client = boto3.client("dynamodb", verify=False)  ← ❌ NEVER
```

---

## 3. VPC Endpoints

### What Is a VPC Endpoint?

By default, your Lambda or EC2 calls DynamoDB over the **public internet** (even though it's all within AWS). A **VPC Endpoint** creates a **private connection** from your VPC directly to DynamoDB — traffic never leaves the AWS network.

```
Without VPC Endpoint:
  Lambda (VPC) ──► Internet Gateway ──► DynamoDB
                   (public internet)

With VPC Endpoint:
  Lambda (VPC) ──► VPC Endpoint ──► DynamoDB
                   (private AWS network, no internet)
```

### Benefits of VPC Endpoints

```
✅ No data transfer cost for DynamoDB traffic
✅ Traffic never leaves the AWS private network
✅ Can block all public DynamoDB access via endpoint policy
✅ Lower latency (private network vs internet path)
✅ Required for compliance (PCI-DSS, HIPAA, etc.)
```

### Create VPC Endpoint in AWS Console

1. Go to **VPC** → **Endpoints** → **"Create endpoint"**
2. **Service category:** AWS services
3. **Service name:** Search for `com.amazonaws.us-east-1.dynamodb`
4. **VPC:** Select your VPC
5. **Route tables:** Select the route tables for your Lambda/EC2 subnets
6. **Policy:** Full access (or restrict with a custom policy)
7. Click **"Create endpoint"**

### Create VPC Endpoint in Python

```python
ec2 = boto3.client("ec2", region_name="us-east-1")

# Get your VPC and route table IDs first
vpcs = ec2.describe_vpcs(Filters=[{"Name": "isDefault", "Values": ["true"]}])
vpc_id = vpcs["Vpcs"][0]["VpcId"]

route_tables = ec2.describe_route_tables(
    Filters=[{"Name": "vpc-id", "Values": [vpc_id]}]
)
rt_ids = [rt["RouteTableId"] for rt in route_tables["RouteTables"]]

# Create the endpoint
response = ec2.create_vpc_endpoint(
    VpcEndpointType="Gateway",
    VpcId=vpc_id,
    ServiceName="com.amazonaws.us-east-1.dynamodb",
    RouteTableIds=rt_ids,
)
endpoint_id = response["VpcEndpoint"]["VpcEndpointId"]
print(f"✅ VPC Endpoint created: {endpoint_id}")
print(f"   Traffic to DynamoDB now routes through private AWS network")
```

### VPC Endpoint Policy — Restrict to One Table

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:Query", "dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/EcommerceApp"
    },
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "dynamodb:*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:ResourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

> 💡 **Teaching Point:** The Deny statement above prevents any traffic from your VPC from reaching DynamoDB tables in OTHER AWS accounts — a critical security control to prevent data exfiltration.

---

## 4. CloudWatch Metrics & Alarms

### Key DynamoDB Metrics to Monitor

| Metric | What It Measures | Alert When |
|---|---|---|
| `ConsumedReadCapacityUnits` | RCUs used per second | > 80% of provisioned |
| `ConsumedWriteCapacityUnits` | WCUs used per second | > 80% of provisioned |
| `ReadThrottleEvents` | Reads rejected due to throttling | > 0 (any throttling is bad) |
| `WriteThrottleEvents` | Writes rejected due to throttling | > 0 (any throttling is bad) |
| `SystemErrors` | DynamoDB internal errors (5xx) | > 0 |
| `UserErrors` | Client request errors (4xx) | Spike above baseline |
| `SuccessfulRequestLatency` | P99 latency per operation | > 50ms (investigate) |
| `TransactionConflict` | Transaction conflicts | > 0 in steady state |
| `AccountMaxTableLevelReads` | Account-level read throttle | Approaching limit |

### View Metrics in AWS Console

1. Go to your table → **"Monitor"** tab
2. You'll see pre-built graphs for: Read/Write capacity, Throttled requests, Latency, Errors
3. Click any graph → **"View in CloudWatch"** for detailed analysis
4. Change time range (1h, 3h, 12h, 1d, 1w) to spot patterns

### Create CloudWatch Alarms in Python

```python
def create_throttle_alarm(table_name, operation, sns_topic_arn):
    """Alert immediately on ANY throttling — throttling = user impact"""
    cw.put_metric_alarm(
        AlarmName=f"{table_name}-{operation}-Throttle-Alert",
        AlarmDescription=f"DynamoDB {operation} throttling on {table_name}",
        MetricName=f"{operation}ThrottleEvents",
        Namespace="AWS/DynamoDB",
        Dimensions=[{"Name": "TableName", "Value": table_name}],
        Statistic="Sum",
        Period=60,           # evaluate every 60 seconds
        EvaluationPeriods=1, # alert after 1 period of violation
        Threshold=1,         # alert on ANY throttle event
        ComparisonOperator="GreaterThanOrEqualToThreshold",
        TreatMissingData="notBreaching",
        AlarmActions=[sns_topic_arn],
    )
    print(f"✅ Throttle alarm created: {table_name}-{operation}-Throttle-Alert")


def create_latency_alarm(table_name, operation, threshold_ms, sns_topic_arn):
    """Alert when p99 latency exceeds threshold"""
    cw.put_metric_alarm(
        AlarmName=f"{table_name}-{operation}-HighLatency",
        AlarmDescription=f"DynamoDB {operation} p99 latency > {threshold_ms}ms",
        MetricName="SuccessfulRequestLatency",
        Namespace="AWS/DynamoDB",
        Dimensions=[
            {"Name": "TableName",   "Value": table_name},
            {"Name": "Operation",   "Value": operation},
        ],
        ExtendedStatistic="p99",  # p99 latency
        Period=300,               # 5-minute window
        EvaluationPeriods=2,      # alert after 2 consecutive violations
        Threshold=threshold_ms,
        ComparisonOperator="GreaterThanThreshold",
        TreatMissingData="notBreaching",
        AlarmActions=[sns_topic_arn],
    )
    print(f"✅ Latency alarm created: {table_name}-{operation}-HighLatency")


def create_system_error_alarm(table_name, sns_topic_arn):
    """Alert on any DynamoDB internal 5xx errors"""
    cw.put_metric_alarm(
        AlarmName=f"{table_name}-SystemErrors",
        AlarmDescription=f"DynamoDB internal errors on {table_name}",
        MetricName="SystemErrors",
        Namespace="AWS/DynamoDB",
        Dimensions=[{"Name": "TableName", "Value": table_name}],
        Statistic="Sum",
        Period=60,
        EvaluationPeriods=1,
        Threshold=1,
        ComparisonOperator="GreaterThanOrEqualToThreshold",
        TreatMissingData="notBreaching",
        AlarmActions=[sns_topic_arn],
    )
    print(f"✅ System error alarm created: {table_name}-SystemErrors")


# Create alarms for EcommerceApp
sns_topic = "arn:aws:sns:us-east-1:123456789012:production-alerts"  # your SNS topic ARN

create_throttle_alarm("EcommerceApp", "Read",  sns_topic)
create_throttle_alarm("EcommerceApp", "Write", sns_topic)
create_latency_alarm("EcommerceApp",  "GetItem", threshold_ms=10,  sns_topic=sns_topic)
create_latency_alarm("EcommerceApp",  "Query",   threshold_ms=20,  sns_topic=sns_topic)
create_system_error_alarm("EcommerceApp", sns_topic)
```

### Read Metrics Programmatically

```python
from datetime import datetime, timedelta, timezone

def get_throttle_count(table_name, hours=1):
    """Get total throttle events in the last N hours"""
    end_time   = datetime.now(timezone.utc)
    start_time = end_time - timedelta(hours=hours)

    for operation in ["Read", "Write"]:
        response = cw.get_metric_statistics(
            Namespace="AWS/DynamoDB",
            MetricName=f"{operation}ThrottleEvents",
            Dimensions=[{"Name": "TableName", "Value": table_name}],
            StartTime=start_time,
            EndTime=end_time,
            Period=3600,
            Statistics=["Sum"]
        )
        total = sum(dp["Sum"] for dp in response["Datapoints"])
        status = "🔴 THROTTLING!" if total > 0 else "✅ No throttling"
        print(f"  {operation} throttle events (last {hours}h): {int(total)}  {status}")

def get_consumed_capacity(table_name, hours=1):
    """Check how much capacity was consumed"""
    end_time   = datetime.now(timezone.utc)
    start_time = end_time - timedelta(hours=hours)

    for unit, metric in [("Read", "ConsumedReadCapacityUnits"), ("Write", "ConsumedWriteCapacityUnits")]:
        response = cw.get_metric_statistics(
            Namespace="AWS/DynamoDB",
            MetricName=metric,
            Dimensions=[{"Name": "TableName", "Value": table_name}],
            StartTime=start_time,
            EndTime=end_time,
            Period=3600,
            Statistics=["Sum", "Average", "Maximum"]
        )
        if response["Datapoints"]:
            dp = response["Datapoints"][0]
            print(f"  {unit} capacity (last {hours}h): sum={dp['Sum']:.0f}  avg/sec={dp['Average']:.2f}  peak={dp['Maximum']:.2f}")
        else:
            print(f"  {unit} capacity: no data (table may be idle)")

print("=== EcommerceApp Health Check ===")
get_throttle_count("EcommerceApp", hours=1)
get_consumed_capacity("EcommerceApp", hours=1)
```

---

## 5. Error Handling & Retries

### DynamoDB Error Categories

```
4xx Client Errors — your code is doing something wrong:
  ValidationException          → Bad request format or missing required attribute
  ResourceNotFoundException    → Table or index does not exist
  ConditionalCheckFailedException → Condition expression evaluated to false
  TransactionCanceledException → One or more transaction conditions failed
  ItemCollectionSizeLimitExceededException → LSI partition exceeded 10 GB
  RequestLimitExceeded         → Too many requests per second (account limit)

5xx Server Errors — DynamoDB internal issue, always retry:
  InternalServerError          → DynamoDB internal failure
  ServiceUnavailable           → DynamoDB temporarily unavailable
  ProvisionedThroughputExceededException → Throttled — retry with backoff
```

### Exponential Backoff — The Right Way to Retry

```python
import time
import random
from botocore.exceptions import ClientError

def dynamodb_call_with_retry(func, max_retries=5, base_delay=0.1):
    """
    Execute a DynamoDB operation with exponential backoff + jitter.
    Handles throttling and transient errors automatically.
    """
    retryable_errors = {
        "ProvisionedThroughputExceededException",
        "RequestLimitExceeded",
        "InternalServerError",
        "ServiceUnavailable",
    }

    for attempt in range(max_retries + 1):
        try:
            return func()

        except ClientError as e:
            error_code = e.response["Error"]["Code"]

            if error_code in retryable_errors and attempt < max_retries:
                # Exponential backoff with full jitter
                # Full jitter: sleep(random(0, base_delay * 2^attempt))
                delay = random.uniform(0, base_delay * (2 ** attempt))
                print(f"  ⚠️  {error_code} — retry {attempt + 1}/{max_retries} in {delay:.2f}s")
                time.sleep(delay)

            else:
                # Non-retryable error or max retries exceeded
                raise

    raise Exception(f"Max retries ({max_retries}) exceeded")


# Usage examples
def safe_get(pk, sk):
    return dynamodb_call_with_retry(
        lambda: table.get_item(Key={"PK": pk, "SK": sk})
    )

def safe_put(item):
    return dynamodb_call_with_retry(
        lambda: table.put_item(Item=item)
    )

# Test it
try:
    response = safe_get("USER#u_001", "PROFILE")
    print(f"✅ Got item: {response.get('Item', {}).get('name', 'not found')}")
except ClientError as e:
    print(f"❌ Failed after retries: {e.response['Error']['Code']}")
```

### Handling Specific Errors

```python
from botocore.exceptions import ClientError
from decimal import Decimal

def robust_update_stock(product_id, delta):
    """Update stock with full error handling"""
    try:
        response = table.update_item(
            Key={"PK": f"PRODUCT#{product_id}", "SK": "DETAILS"},
            UpdateExpression="ADD stock :delta",
            ConditionExpression="attribute_exists(PK) AND stock >= :min",
            ExpressionAttributeValues={
                ":delta": delta,
                ":min":   0 if delta > 0 else abs(delta)   # prevent negative stock
            },
            ReturnValues="UPDATED_NEW"
        )
        new_stock = response["Attributes"]["stock"]
        print(f"✅ Stock updated → {new_stock} units remaining")
        return new_stock

    except ClientError as e:
        code = e.response["Error"]["Code"]

        if code == "ConditionalCheckFailedException":
            print("❌ Update rejected — product not found or insufficient stock")
            return None

        elif code == "ValidationException":
            print(f"❌ Bad request: {e.response['Error']['Message']}")
            return None

        elif code == "ProvisionedThroughputExceededException":
            print("⚠️  Throttled — use retry with backoff")
            raise   # let the caller's retry logic handle it

        elif code == "InternalServerError":
            print("⚠️  DynamoDB internal error — safe to retry")
            raise

        else:
            print(f"❌ Unexpected error: {code} — {e.response['Error']['Message']}")
            raise


# Handle transaction cancellation with detailed reasons
def transfer_with_error_details(from_id, to_id, amount):
    try:
        dynamodb.meta.client.transact_write(
            TransactItems=[
                {
                    "Update": {
                        "TableName": "EcommerceApp",
                        "Key": {"PK": {"S": f"PRODUCT#{from_id}"}, "SK": {"S": "DETAILS"}},
                        "UpdateExpression": "ADD stock :d",
                        "ConditionExpression": "stock >= :amt",
                        "ExpressionAttributeValues": {
                            ":d":   {"N": str(-amount)},
                            ":amt": {"N": str(amount)}
                        }
                    }
                }
            ]
        )
        print("✅ Transaction succeeded")

    except ClientError as e:
        if e.response["Error"]["Code"] == "TransactionCanceledException":
            reasons = e.response.get("CancellationReasons", [])
            for i, reason in enumerate(reasons):
                code = reason.get("Code", "None")
                msg  = reason.get("Message", "")
                if code != "None":
                    print(f"  ❌ Operation {i+1} failed: {code} — {msg}")
        else:
            raise
```

### Configure SDK-Level Retries

```python
from botocore.config import Config

# Configure boto3 to retry automatically with exponential backoff
config = Config(
    retries={
        "max_attempts": 10,        # retry up to 10 times
        "mode": "adaptive"         # adaptive mode: adjusts retry rate based on throttling
        # alternatives: "standard" (fixed backoff) or "legacy" (older behavior)
    },
    connect_timeout=5,             # seconds to establish connection
    read_timeout=10,               # seconds to wait for response
)

dynamodb_with_retry = boto3.resource(
    "dynamodb",
    region_name="us-east-1",
    config=config
)
table = dynamodb_with_retry.Table("EcommerceApp")
print("✅ DynamoDB client configured with adaptive retry mode")
```

---

## 6. Cost Optimization Tips

### Tip 1 — Choose the Right Capacity Mode

```python
def check_and_recommend_capacity(table_name):
    """
    Analyse consumed capacity vs provisioned to recommend
    the right capacity mode.
    """
    desc = client.describe_table(TableName=table_name)
    billing = desc["Table"].get("BillingModeSummary", {})
    mode    = billing.get("BillingMode", "PROVISIONED")

    print(f"Current mode: {mode}")

    if mode == "PROVISIONED":
        provisioned = desc["Table"]["ProvisionedThroughput"]
        print(f"  Provisioned RCU: {provisioned['ReadCapacityUnits']}")
        print(f"  Provisioned WCU: {provisioned['WriteCapacityUnits']}")
        print("""
  Recommendation guide:
    Utilisation consistently < 20%  → switch to On-Demand (you're over-provisioning)
    Utilisation consistently > 80%  → increase capacity or enable Auto Scaling
    Traffic is predictable & steady → stay Provisioned (cheaper at scale)
    Traffic is spiky/unpredictable  → switch to On-Demand
        """)
    else:
        print("  On-Demand mode — paying per request")
        print("  Switch to Provisioned if traffic becomes predictable (typically cheaper at scale)")

check_and_recommend_capacity("EcommerceApp")
```

### Tip 2 — Avoid Costly Scans in Production

```python
# ❌ NEVER do this in a user-facing API:
def get_all_pending_orders_bad():
    response = table.scan(
        FilterExpression=Attr("status").eq("PENDING")
    )
    return response["Items"]
    # Cost: reads EVERY item in the table. 1M items = 250,000 RCUs

# ✅ Use a GSI instead:
def get_all_pending_orders_good():
    response = table.query(
        IndexName="GSI1",
        KeyConditionExpression=Key("GSI1PK").eq("STATUS#PENDING")
    )
    return response["Items"]
    # Cost: reads only PENDING items. Same result, fraction of the RCUs.
```

### Tip 3 — Use Projection Expressions to Reduce Read Cost

```python
# ❌ Fetching full items when you only need two fields:
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001")
)
# Returns all attributes of every item — large payload, slow

# ✅ Project only the fields you need:
response = table.query(
    KeyConditionExpression=Key("PK").eq("USER#u_001"),
    ProjectionExpression="SK, #n, totalUSD",
    ExpressionAttributeNames={"#n": "name"}
)
# Returns only 3 fields per item — smaller payload, faster network transfer
# Note: RCU cost is the same (full item read internally), but reduces bandwidth
```

### Tip 4 — Use BatchGetItem Instead of Multiple GetItem Calls

```python
import time

product_ids = [f"p_{i:03d}" for i in range(1, 21)]  # 20 products

# ❌ Slow and wasteful — 20 separate API calls:
def fetch_products_slow(ids):
    start = time.time()
    results = []
    for pid in ids:
        r = table.get_item(Key={"PK": f"PRODUCT#{pid}", "SK": "DETAILS"})
        if r.get("Item"):
            results.append(r["Item"])
    print(f"  Individual GetItem: {(time.time()-start)*1000:.0f}ms, {len(ids)} API calls")
    return results

# ✅ Fast — 1 API call for up to 100 items:
def fetch_products_fast(ids):
    start = time.time()
    response = dynamodb.meta.client.batch_get_item(
        RequestItems={
            "EcommerceApp": {
                "Keys": [{"PK": {"S": f"PRODUCT#{pid}"}, "SK": {"S": "DETAILS"}} for pid in ids]
            }
        }
    )
    results = response["Responses"].get("EcommerceApp", [])
    print(f"  BatchGetItem: {(time.time()-start)*1000:.0f}ms, 1 API call")
    return results
```

### Tip 5 — Set TTL to Auto-Delete Stale Data

```python
# Instead of paying for storage of old data forever,
# auto-delete it with TTL (zero cost for TTL deletions)

import time

def write_with_retention(table_obj, item, retain_days):
    """Write any item with an automatic TTL-based expiry"""
    item["ttl"] = int(time.time()) + (retain_days * 86400)
    table_obj.put_item(Item=item)

# Examples
write_with_retention(table, {
    "PK": "LOG#2024-01-15", "SK": f"EVENT#{time.time()}",
    "message": "User login", "userId": "u_001"
}, retain_days=90)    # audit logs — keep 90 days

write_with_retention(table, {
    "PK": "CART#u_001", "SK": "ITEMS",
    "items": [{"productId": "p_001", "qty": 2}]
}, retain_days=7)     # abandoned carts — auto-delete after 7 days

print("✅ Items written with TTL — DynamoDB will auto-clean at no cost")
```

### Tip 6 — Right-Size GSI Projections

```python
# ❌ Using ALL projection on a GSI you only query for 2 fields:
#    Wastes storage by copying every attribute into the index

# ✅ Use INCLUDE to project only what the index queries need:
client.update_table(
    TableName="EcommerceApp",
    AttributeDefinitions=[
        {"AttributeName": "GSI1PK", "AttributeType": "S"},
        {"AttributeName": "GSI1SK", "AttributeType": "S"},
    ],
    GlobalSecondaryIndexUpdates=[
        {
            "Create": {
                "IndexName": "GSI1-optimized",
                "KeySchema": [
                    {"AttributeName": "GSI1PK", "KeyType": "HASH"},
                    {"AttributeName": "GSI1SK", "KeyType": "RANGE"},
                ],
                "Projection": {
                    "ProjectionType": "INCLUDE",
                    "NonKeyAttributes": ["name", "status", "totalUSD"]  # only what queries need
                },
                "BillingMode": "PAY_PER_REQUEST"
            }
        }
    ]
)
print("✅ Optimised GSI created with INCLUDE projection — saves storage costs")
```

### Cost Optimization Checklist

```
Before going to production, verify:

Table Design:
  ☐ No hot partitions — PK has high cardinality
  ☐ No unbounded Scans in user-facing code paths
  ☐ Access patterns covered by Query (not Scan)
  ☐ GSIs use INCLUDE projection where possible (not ALL)

Capacity:
  ☐ On-Demand for dev/test and unpredictable traffic
  ☐ Provisioned + Auto Scaling for steady production traffic
  ☐ Auto Scaling target utilisation set to 70%
  ☐ Provisioned min/max capacity sized correctly

Data Lifecycle:
  ☐ TTL enabled for all time-limited data
  ☐ PITR enabled (continuous backup)
  ☐ Old GSIs cleaned up if no longer used

Operations:
  ☐ BatchGetItem used wherever multiple items fetched
  ☐ ProjectionExpression used in all queries
  ☐ SDK retry mode set to "adaptive"
  ☐ CloudWatch alarms active for throttling and errors
```

---

## 7. Hands-On: Production Hardening Checklist

### AWS Console — Final Production Checklist

Work through each item in the console before declaring your table production-ready:

```
Security:
  ☐ IAM table → Verify no wildcard * actions or resources
  ☐ Table encryption → Confirm key type matches compliance requirement
  ☐ VPC Endpoint → Created and route tables updated (if Lambda is in a VPC)

Reliability:
  ☐ PITR → Additional settings → Enable PITR
  ☐ On-demand backup → Create a manual backup before first deploy
  ☐ Table → Confirm billing mode matches your traffic pattern

Observability:
  ☐ Monitor tab → Review all metric graphs (no red spikes)
  ☐ CloudWatch → Throttle alarms created for Read + Write
  ☐ CloudWatch → Latency alarm created for GetItem and Query
  ☐ CloudWatch → SystemErrors alarm created
  ☐ SNS Topic → Alarms route to your on-call channel (Slack, PagerDuty)
```

### Full Production Hardening Script

```python
import boto3
import json
from botocore.config import Config
from botocore.exceptions import ClientError
from datetime import datetime

TABLE_NAME  = "EcommerceApp"
REGION      = "us-east-1"
SNS_ARN     = "arn:aws:sns:us-east-1:123456789012:production-alerts"  # replace with yours
ACCOUNT_ID  = "123456789012"  # replace with yours

dynamodb = boto3.resource("dynamodb", region_name=REGION,
    config=Config(retries={"max_attempts": 10, "mode": "adaptive"}))
client = boto3.client("dynamodb",   region_name=REGION)
cw     = boto3.client("cloudwatch", region_name=REGION)

def log(msg): print(f"\n{'─'*55}\n{msg}")


# ── CHECK 1: Table Status ────────────────────────────────
log("CHECK 1 — Table status and configuration")

desc = client.describe_table(TableName=TABLE_NAME)["Table"]
print(f"  Table:        {desc['TableName']}")
print(f"  Status:       {desc['TableStatus']}")
print(f"  Items:        {desc.get('ItemCount', 0):,}")
print(f"  Size:         {desc.get('TableSizeBytes', 0) / 1024:.1f} KB")
billing = desc.get("BillingModeSummary", {}).get("BillingMode", "PROVISIONED")
print(f"  Billing mode: {billing}")
gsi_count = len(desc.get("GlobalSecondaryIndexes", []))
print(f"  GSIs:         {gsi_count}")


# ── CHECK 2: Encryption ──────────────────────────────────
log("CHECK 2 — Encryption at rest")

sse = desc.get("SSEDescription", {})
sse_status = sse.get("Status", "ENABLED")
sse_type   = sse.get("SSEType", "AES256")
print(f"  Encryption status: {sse_status}")
print(f"  SSE type:          {sse_type}")
print(f"  {'✅ Encrypted' if sse_status in ('ENABLED', 'UPDATING') else '⚠️  Check encryption config'}")


# ── CHECK 3: PITR ────────────────────────────────────────
log("CHECK 3 — Point-in-Time Recovery")

try:
    backups = client.describe_continuous_backups(TableName=TABLE_NAME)
    pitr = backups["ContinuousBackupsDescription"]["PointInTimeRecoveryDescription"]
    status = pitr["PointInTimeRecoveryStatus"]
    print(f"  PITR status: {status}")
    if status == "ENABLED":
        print(f"  ✅ PITR enabled")
        print(f"     Earliest restore: {pitr.get('EarliestRestorableDateTime', 'pending')}")
        print(f"     Latest restore:   {pitr.get('LatestRestorableDateTime', 'pending')}")
    else:
        print("  ⚠️  PITR is DISABLED — enabling now...")
        client.update_continuous_backups(
            TableName=TABLE_NAME,
            PointInTimeRecoverySpecification={"PointInTimeRecoveryEnabled": True}
        )
        print("  ✅ PITR enabled")
except ClientError as e:
    print(f"  ❌ Could not check PITR: {e}")


# ── CHECK 4: CloudWatch Alarms ───────────────────────────
log("CHECK 4 — Creating CloudWatch production alarms")

alarms_to_create = [
    {
        "AlarmName":         f"{TABLE_NAME}-ReadThrottle",
        "MetricName":        "ReadThrottleEvents",
        "Statistic":         "Sum",
        "Threshold":         1,
        "AlarmDescription":  "Read throttling detected",
    },
    {
        "AlarmName":         f"{TABLE_NAME}-WriteThrottle",
        "MetricName":        "WriteThrottleEvents",
        "Statistic":         "Sum",
        "Threshold":         1,
        "AlarmDescription":  "Write throttling detected",
    },
    {
        "AlarmName":         f"{TABLE_NAME}-SystemErrors",
        "MetricName":        "SystemErrors",
        "Statistic":         "Sum",
        "Threshold":         1,
        "AlarmDescription":  "DynamoDB internal errors detected",
    },
]

for alarm in alarms_to_create:
    try:
        cw.put_metric_alarm(
            AlarmName=alarm["AlarmName"],
            AlarmDescription=alarm["AlarmDescription"],
            MetricName=alarm["MetricName"],
            Namespace="AWS/DynamoDB",
            Dimensions=[{"Name": "TableName", "Value": TABLE_NAME}],
            Statistic=alarm["Statistic"],
            Period=60,
            EvaluationPeriods=1,
            Threshold=alarm["Threshold"],
            ComparisonOperator="GreaterThanOrEqualToThreshold",
            TreatMissingData="notBreaching",
            AlarmActions=[SNS_ARN],
        )
        print(f"  ✅ Alarm: {alarm['AlarmName']}")
    except ClientError as e:
        print(f"  ❌ Failed to create alarm {alarm['AlarmName']}: {e}")


# ── CHECK 5: Pre-Deploy Backup ───────────────────────────
log("CHECK 5 — Creating pre-deployment on-demand backup")

backup_name = f"pre-deploy-{datetime.utcnow().strftime('%Y%m%d-%H%M%S')}"
try:
    response = client.create_backup(TableName=TABLE_NAME, BackupName=backup_name)
    backup_arn = response["BackupDetails"]["BackupArn"]
    print(f"  ✅ Backup created: {backup_name}")
    print(f"     ARN: {backup_arn}")
except ClientError as e:
    print(f"  ❌ Backup failed: {e}")


# ── CHECK 6: SDK Config ──────────────────────────────────
log("CHECK 6 — Verify SDK retry configuration")

config = Config(retries={"max_attempts": 10, "mode": "adaptive"})
prod_table = boto3.resource("dynamodb", region_name=REGION, config=config).Table(TABLE_NAME)

# Verify it works
try:
    response = prod_table.get_item(Key={"PK": "USER#u_001", "SK": "PROFILE"})
    item = response.get("Item")
    print(f"  ✅ Production client OK — adaptive retry enabled")
    print(f"     Test read: {item.get('name', 'item found') if item else 'no item (table may be empty)'}")
except ClientError as e:
    print(f"  ❌ Client test failed: {e}")


# ── FINAL REPORT ─────────────────────────────────────────
log("🎉 Production Hardening Complete!")

print(f"""
  Table:      {TABLE_NAME}
  Region:     {REGION}
  Encryption: ✅ Enabled at rest (TLS always on in transit)
  PITR:       ✅ 35-day rolling backup
  Backup:     ✅ Pre-deploy snapshot created
  Alarms:     ✅ Read/Write throttle + System errors → SNS
  SDK:        ✅ Adaptive retry mode (10 attempts)

  Your DynamoDB table is production-ready! 🚀
""")
```

---

## Section Summary

| Concept | Key Takeaway |
|---|---|
| **IAM Least Privilege** | Grant only the specific actions and resources each service needs |
| **Table-Level IAM** | Restrict access to specific table ARN including `/index/*` for GSIs |
| **Item-Level IAM** | `dynamodb:LeadingKeys` — users only access their own partition key |
| **Encryption at Rest** | Always on by default · choose AWS Owned (free), AWS Managed, or CMK |
| **Encryption in Transit** | TLS enforced by SDK — no configuration needed, never disable |
| **VPC Endpoint** | Private routing · no internet · required for compliance workloads |
| **Throttle Alarms** | Alert on ANY throttle event — threshold = 1, period = 60s |
| **Latency Alarms** | Use p99 statistic — average hides tail latency problems |
| **SDK Retry Mode** | Use `"adaptive"` — adjusts rate based on throttling signals |
| **Exponential Backoff** | Always use jitter to avoid thundering herd on retry storms |
| **TransactionCanceledException** | Parse `CancellationReasons` array for per-operation failure details |
| **Avoid Scans** | Replace production Scans with GSI Queries — often 10,000x cheaper |
| **BatchGetItem** | Replace N individual GetItem calls with one batch call |
| **TTL** | Free auto-deletion — use for sessions, logs, carts, rate-limit counters |
| **GSI Projections** | Use INCLUDE not ALL when your queries only need specific fields |
| **Production Checklist** | Encryption + PITR + Backup + Alarms + Retry config before every deploy |

---

*YouTube Reference · DynamoDB Series · Section 08 of 08*

---

> 📌 **End of DynamoDB Complete Reference Guide**
> Sections 01–08 · Console-first · Python (boto3) examples throughout
> YouTube Series by your channel name
