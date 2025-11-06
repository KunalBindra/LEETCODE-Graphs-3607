# LEETCODE-Graphs-3607
---

# ✅ **Input**

```
c = 5
connections = [[1,2],[2,3],[3,4],[4,5]]
queries = [[1,3],[2,1],[1,1],[2,2],[1,2]]
```

---

# ✅ **Step 1: Build Adjacency List**

Graph is a chain:
1–2–3–4–5

Adjacency:

```
1 → [2]
2 → [1,3]
3 → [2,4]
4 → [3,5]
5 → [4]
```

---

# ✅ **Step 2: DFS to Find Components**

Start with node=1 (unvisited), so `C_Id = 1`.

DFS visits:

```
1 → 2 → 3 → 4 → 5
```

Everything is connected.

So:

```
C_of = [0,1,1,1,1,1]   (index 0 unused)
CS = {
   1 : TreeSet{1,2,3,4,5}
}
```

Only one component (ID = 1).

---

# ✅ **Step 3: Process Queries**

Initial:

```
CS[1] = {1,2,3,4,5}
```

---

---

## ✅ **Query 1: [1,3]**

Type 1 → ask for node 3.

Component ID = `C_of[3] = 1`
Set = `{1,2,3,4,5}`

Set **contains 3**, so return:

✅ **Output: 3**

---

## ✅ **Query 2: [2,1]**

Type 2 → remove node 1.

Set becomes:

```
{2,3,4,5}
```

(No output for type 2)

---

## ✅ **Query 3: [1,1]**

Type 1 → ask for node 1.

Set = `{2,3,4,5}`
Set does **NOT contain 1**.

So return **smallest element** = 2.

✅ **Output: 2**

---

## ✅ **Query 4: [2,2]**

Remove node 2.

Set becomes:

```
{3,4,5}
```

(No output)

---

## ✅ **Query 5: [1,2]**

Type 1 → ask for node 2.

Set = `{3,4,5}`
Does not contain 2 → return first() = 3.

✅ **Output: 3**

---

# ✅ **FINAL OUTPUT**

Collect type-1 outputs:

```
[3, 2, 3]
```

✅ **Matches your output.**

---
