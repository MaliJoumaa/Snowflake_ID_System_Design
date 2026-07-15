# Snowflake ID Generation

_A system design guide: how to generate billions of unique IDs every day_

---

A Snowflake ID is a **64-bit number** used to create **billions of unique IDs every day**. It was created by Twitter in 2010 to generate IDs for tweets, and today the same idea is used by companies like Discord, Instagram, and Sony. This document explains the problem it solves, how the ID is built, the pitfalls to watch out for, and when you should use it.

---

## <u>1) The Billion ID Problem</u>

Before designing anything, we need to know what a "good" ID looks like at massive scale. Core ID requirements:

- **Unique across the globe**: no two machines should ever create the same ID, even if they never talk to each other.
- **64-bit number**: fits perfectly in a standard BIGINT database column.
- **Compact**: half the size of a UUID (128 bits), so it saves storage and memory.
- **Fast with DB**: inserts should stay fast and keep the index healthy.
- **Roughly sortable by time**: a newer ID is always a bigger number, so sorting by ID = sorting by creation time.
- **Massive throughput**: must support millions of IDs per second across many machines.

---

## <u>2) Problems Faced with ID Generation</u>

### <u>Option A: UUID (Universally Unique ID)</u>

- **Good for uniqueness**: the chance of two random UUIDs colliding is basically zero.
- **Bad for the DB**: it is 128 bits (double the size of Snowflake) and completely random.
    - Because it is random, each new ID gets **shoved into a random spot in the DB index**.
    - This **shatters the index into a million pieces** (constant page splits and fragmentation).
    - **Performance is decreased**: inserts and reads get slower as the table grows.

### <u>Option B: Sequential IDs (one central counter)</u>

To solve the UUID issues we can generate IDs in a **sequential order** (1, 2, 3, ...) from one central server. However, there are drawbacks:

- **Single Point of Failure**: one central server generates all the IDs. It is bound to fail eventually, and when it does, every service that needs an ID stops working.
- **Performance bottleneck**: one server can't keep up with thousands or millions of machines requesting IDs, and every single request costs a network round trip.

---

## <u>3) The Snowflake Solution</u>

- Snowflake supports **thousands to millions of IDs per second**.
- **Decentralized**: every machine generates its own IDs locally. No central server, no coordination, no single point of failure.
- **Time-ordered**: IDs naturally sort by creation time.
- **The trick:** pack the current time, the machine's identity, and a counter into one 64-bit number. The combination of the three is what guarantees uniqueness.

---

## <u>4) Anatomy of the Snowflake ID</u>

There are 4 pieces that make up the unique 64-bit Snowflake ID:

```
+------+--------------------+------------+-----------+
| Sign |     Timestamp      | Machine ID | Sequence  |
| 1bit |      41 bits       |  10 bits   |  12 bits  |
+------+--------------------+------------+-----------+
```

| Part                        | Bits | What it does and why it exists                                                                                                                                                                              |
| --------------------------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sign bit**                | 1    | Always 0. Databases and most languages treat 64-bit numbers as signed, so keeping this bit at 0 guarantees the ID is always a positive number.                                                              |
| **Timestamp**               | 41   | Milliseconds since a custom epoch, which is a start date the company picks (Twitter chose Nov 2010). 41 bits of milliseconds gives about 69 years of IDs. This is the part that makes IDs sortable by time. |
| **Machine ID**              | 10   | Identifies which machine created the ID. 2^10 = 1,024 machines can generate IDs at the same time without ever colliding. Some setups split it into 5 bits for the datacenter + 5 bits for the worker.       |
| **Sequence (Time Counter)** | 12   | A counter that resets to 0 at every new millisecond. 2^12 = 4,096 IDs per millisecond per machine. If a machine uses all 4,096, it simply waits for the next millisecond.                                   |

### <u>Key numbers at a glance</u>

|                                     |                                                    |
| ----------------------------------- | -------------------------------------------------- |
| **Total size**                      | 64 bits (fits in a standard BIGINT column)         |
| **Lifetime**                        | About 69 years from the custom epoch               |
| **Max machines at once**            | 1,024                                              |
| **IDs per millisecond per machine** | 4,096                                              |
| **Theoretical system-wide max**     | Over 4 million IDs per millisecond (1,024 x 4,096) |

---

## <u>5) Real-Time Pitfalls</u>

### <u>Pitfall 1: Clock Drift</u>

- Server clocks are not perfect: they **drift**, and time-sync software (NTP) can even jump a clock **backwards**.
- If the clock moves backwards, the machine may reuse a timestamp it already used → **duplicate IDs**.
- **Fix:** the generator remembers the last timestamp it used. If the current time is earlier than that, it refuses to generate (it waits or throws an error) until the clock catches back up.

### <u>Pitfall 2: Race Condition</u>

- Two threads on the **same machine** ask for an ID in the **same millisecond**.
- Both read the same sequence value before either one updates it → **two identical IDs**.

### <u>Solution: Atomic Operation</u>

- The "read the counter and increment it" step is done as **one single, uninterruptible operation** (an atomic increment, compare-and-swap, or a lock).
- This guarantees no two threads can ever grab the same sequence number, no matter how many requests arrive at once.

---

## <u>6) Where and Why to Use It</u>

Snowflake is the right choice when all of these boxes are checked:

- **Time order matters for your DB indexes**: since IDs always grow with time, new rows land at the end of the index instead of random spots. No fragmentation, fast inserts, and "give me the latest items" queries become cheap.
- **Traffic is high**: it shines when you need huge volumes of IDs across many servers (tweets, chat messages, orders, events). If a single database with auto-increment can handle your load, Snowflake is overkill.
- **You have a solid plan for managing Machine IDs**: every machine must get a unique Machine ID, or two machines will produce identical IDs. Assign them through configuration or a coordination service (like ZooKeeper) when a machine starts up.
- **You have a way to synchronize the clocks**: the whole design trusts the timestamp, so servers should run NTP to stay in sync, and the generator must handle backward drift (see Pitfall 1).

---

**Author & Copyright Notice**

This document was made by **Mohammad Ali Joumaa**.

© 2026 Mohammad Ali Joumaa. All rights reserved. This document is copyrighted and may not be used, copied, reproduced, or distributed in any form without the express permission of the author.
