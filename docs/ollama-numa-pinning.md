# Ollama on a dual-socket server: from 0.15 to 10.7 tokens/s

**Symptom.** `qwen3:30b-a3b` running on CPU in an LXC container generated about 0.15 tokens/s on a server with two Xeon E5-2680 v3 processors.

**Cause.** Proxmox had spread the container's cores across both sockets. Each socket has its own memory (NUMA), so inference threads kept reaching across to the other processor's memory and waiting for each other.

**Fix.** Keep every Ollama thread on a single socket.

1. See which CPUs belong to each socket:

   ```bash
   lscpu | grep NUMA
   ```

2. Inside the container, restrict the service to the CPUs it has on one of them (example values):

   ```bash
   systemctl set-property ollama AllowedCPUs=13,15,17,40-43,45,47
   ```

**Result.** 10.7 tokens/s with the same model and hardware, about 70 times faster.

The CPU list depends on the cores assigned to the container, so it has to be reviewed if the container is recreated.
