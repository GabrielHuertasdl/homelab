# Ollama on a dual-socket server: from 0.15 to 10.7 tokens/s

**Symptom.** `qwen3:30b-a3b` running on CPU in an LXC container generated about 0.15 tokens/s on a server with two Xeon E5-2680 v3 processors.

**Cause.** Proxmox had spread the container's cores across both sockets. Each socket has its own memory (NUMA), so inference threads kept reaching across to the other processor's memory and waiting for each other. The firmware of this board reports a single NUMA node, so Linux cannot keep threads and memory together on its own.

**Fix.** Keep every Ollama thread on a single socket.

1. See which CPUs belong to each socket. `lscpu | grep NUMA` is not enough here, because it shows one node with every CPU:

   ```bash
   lscpu -e=CPU,SOCKET
   ```

2. On the Proxmox host, pin the container to the cores of one of them in `/etc/pve/lxc/<id>.conf` (socket 1 on this server), then restart the container:

   ```
   lxc.cgroup2.cpuset.cpus: 12-23
   ```

3. Check it from inside the container:

   ```bash
   grep Cpus_allowed_list /proc/$(pgrep -x ollama | head -1)/status
   ```

**Result.** 10.7 tokens/s with the same model and hardware, about 70 times faster.

I first tested this with `AllowedCPUs` on the systemd service. Pinning the container is simpler and keeps every process in it on the same socket. The line has to be added again if the container is recreated.
