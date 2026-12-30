---
title: Overview
description: Seata study notes, starting with the distributed transaction problem and the TC/TM/RM roles.
overview: true
---

# Seata

Seata is an open-source distributed transaction solution for data consistency across services and databases in a microservice architecture.

It brings a cross-service business call into one **global transaction**: TC (Transaction Coordinator), TM (Transaction Manager), and RM (Resource Manager) work together, and if any step fails, the branch transactions that already succeeded are compensated and rolled back.

The default **AT mode** is minimally invasive to business code; the core usage is a single `@GlobalTransactional` on the entry method.

## Notes

- [Quick Start](./quickStart.md): start Seata Server, create the `undo_log` table, add the dependency, configure it, and write your first global transaction
