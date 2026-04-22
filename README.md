# 🐳 KernelSight 

A lightweight container management system built from scratch using Linux cgroups v2 and namespaces. Features an interactive CLI and real-time monitoring dashboard.

## Features

- **Container Isolation**: PID, Mount, UTS, IPC, and Cgroup namespaces
- **Resource Limits**: CPU, Memory, and PID limits via cgroups v2
- **Interactive CLI**: Rich terminal interface with live stats
- **Web Dashboard**: Real-time metrics with WebSocket updates
- **Lightweight**: Minimal dependencies, educational codebase

### Quick Start

The easiest way to start the entire system (backend, frontend, cgroups, and runtime) is using the provided restore script:

```bash
cd ~/projects/container-main
sudo bash scripts/restore.sh
```

Then open your browser to: **http://localhost:5173**

### Manual Build & Run

If you want to run components manually:

```bash
# 1. Setup root filesystem properties and cgroups
sudo bash scripts/restore.sh

# 2. Build the C runtime (if needed)
cd runtime && make && cd ..

# 3. Start Python backend
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
sudo PYTHONPATH=. python3 -m kernelsight.api

# 4. Start dashboard (in another terminal)
cd dashboard
npm install
npm run dev
```

### Usage

#### CLI Commands (Run from `runtime/build`)

```bash
# Start the interactive UI controller
cd ~/projects/container-main
sudo python3 controller.py

# Or use the raw C executable directly:
cd runtime/build
sudo ./kernelsight-runtime create --name myapp --rootfs /tmp/alpine-rootfs
sudo ./kernelsight-runtime start myapp
sudo ./kernelsight-runtime stop myapp
sudo ./kernelsight-runtime list
```

## Architecture

```
kernelsight/
├── runtime/          # C container runtime
│   ├── include/      # Header files
│   ├── src/          # Source files (namespace, cgroup, filesystem)
│   └── cli/          # C CLI for testing
├── backend/          # Python backend
│   └── kernelsight/
│       ├── cli.py    # Rich CLI
│       ├── api.py    # FastAPI + WebSocket
│       ├── wrapper.py # C library bindings
│       └── metrics.py # Cgroup metrics collector
└── dashboard/        # React frontend
    └── src/
        └── App.jsx   # Dashboard UI
```

## How It Works

### Container Creation

1. **Clone with namespaces**: Uses `clone()` syscall with flags like `CLONE_NEWPID`, `CLONE_NEWNS`
2. **Setup cgroup**: Creates a cgroup in `/sys/fs/cgroup/kernelsight/<id>`
3. **Apply limits**: Writes to `memory.max`, `cpu.max`, `pids.max`
4. **Pivot root**: Changes filesystem root to isolated rootfs
5. **Execute command**: Runs the specified command as PID 1 inside container

### Metrics Collection

Reads from cgroup v2 files:
- `memory.current` - Current memory usage
- `cpu.stat` - CPU time consumed  
- `pids.current` - Number of processes

## Requirements

| Component | Requirement |
|-----------|-------------|
| Kernel | Linux 5.0+ |
| Cgroups | v2 (unified hierarchy) |
| Root | Required for namespaces |

## License

MIT License - Educational project for learning container internals.
