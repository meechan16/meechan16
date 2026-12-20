### Hi, I'm Ansh

I build backends that stay correct when things fail: payments, auth, queues, retries.

CS + Applied Maths at IIIT-Delhi, class of '27. Interned at Salesforce in 2026, joining Jio in January 2027.

```
$ curl -X POST /v1/payments -H "Idempotency-Key: order-42"    # sent twice
202  pay_8f3c21  charged once
```

**A payment's life, as I like it**

```
created ──▶ authorized ──▶ captured ──▶ settled
   │              │
   └────▶ failed ◀┘        retried with backoff · never charged twice
```

**Selected work**

- [payment-orchestrator](https://github.com/meechan16/payment-orchestrator): payments that are safe to retry, across providers that time out
- [meechan++ OS](https://github.com/meechan16/SimpleBootloader): a 32-bit operating system written from scratch in C and Assembly
- [pawsh](https://github.com/meechan16/pawsh): a Unix shell with redirection, background jobs and shared-memory history
- [GPU benchmarks](https://github.com/meechan16/GPU-Matrix-Operations-Benchmark-Suite): measuring where CUDA matrix ops actually get fast

Python · C · SQL · PostgreSQL · Redis · Docker

[ansh-varma.vercel.app](https://ansh-varma.vercel.app) · [LinkedIn](https://linkedin.com/in/anshvarma16)
