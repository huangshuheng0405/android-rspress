# Windows

Find a PID.

Suppose you want the process using port 8080:

```bash
netstat -ano | findstr :8080
```

In the output, find the number on the far right of the `LISTENING` line — that is the **PID** occupying the port.

Run the force-kill command:

```bash
taskkill /F /PID 1234
```

> `/F` means force termination.
