# Day 2: Jobs, Steps, and Runners

## **1. Concepts**

### **The "Job" vs. "Step" Mental Model**

This is the most common confusion for beginners.

- **Job:** A unit of work that runs on a **Virtual Machine (Runner)**.
  - It has its own file system.
  - It has its own memory key.
  - **By default, Jobs run in PARALLEL.**
- **Step:** A sequential task running _inside_ a Job.
  - Steps share the same file system (because they are on the same VM).

### **Why this matters?**

If Job A calculates a file, Job B **cannot see it** unless you explicitly share it (using Artifacts - Day 4).
However, Step 1 can create a file, and Step 2 can read it immediately.

### **The `needs` Keyword**

To force order in parallel jobs, we use `needs`.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: ...

  build:
    needs: test # WAIT for 'test' to succeed
    runs-on: ubuntu-latest
    steps: ...
```

---

## **2. Visuals: Parallel vs. Sequential**

**Default Behavior (No `needs`)**

```
[ Job A (VM 1) ] ---------------------> FINISH
[ Job B (VM 2) ] ----------> FINISH
[ Job C (VM 3) ] ---------------------------------> FINISH
```

_Total Time = Max(Time A, Time B, Time C)_

**With `needs: [A]`**

```
[ Job A ] ---------------------> FINISH
                                     \
                                      +---> [ Job B ]
```

---

## **3. Code Examples**

**Example 1: Parallel Jobs (Speed!)**
These run at the same time.

```yaml
jobs:
  lint-go:
    runs-on: ubuntu-latest
    steps: [...]

  lint-python:
    runs-on: ubuntu-latest
    steps: [...]
```

**Example 2: Fan-In Pattern (The Gatekeeper)**
Run multiple tests, only deploy if ALL pass.

```yaml
jobs:
  unit-tests: ...
  integration-tests: ...

  deploy:
    needs: [unit-tests, integration-tests] # List both!
    runs-on: ubuntu-latest
    steps: ...
```

---

## **4. References**

- [Using Jobs in a Workflow](https://docs.github.com/en/actions/using-jobs/using-jobs-in-a-workflow)
- [Defining Prerequisite Jobs (`needs`)](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idneeds)

---

## **5. The Challenge: Platform Ticket PT-102**

**Context:** We have a new Rust application. The security team wants to scan dependencies, and the QA team wants to run unit tests. The Release team says we can ONLY build the binary if _both_ Security and QA pass.

**Objective:** Create a pipeline with **3 Jobs** that handles dependencies correctly.

**Requirements:**

1.  **File Location:** `.github/workflows/day-2.yaml`
2.  **Triggers:** Only on `push` to `main`, only for `day-2/**`.
3.  **Job 1: `security`**
    - Steps: Checkout, then run `echo "Scanning dependencies..."`
4.  **Job 2: `test`**
    - Steps: Checkout, then run `echo "Running unit tests..."`
5.  **Job 3: `build`**
    - **CRITICAL:** Must wait for BOTH `security` and `test` to pass.
    - Steps:
      - Checkout.
      - Setup Rust (use `actions-rs/toolchain@v1` or just rely on `cargo` being present on ubuntu-latest).
      - Run `rustc day-2/main.rs` (Compiles the code).
      - Run `./main` (Run the binary).

**Constraints:**

- `security` and `test` should run in **PARALLEL** (simultaneously).
- `build` must run **LAST**.
