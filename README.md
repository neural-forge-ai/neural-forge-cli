# NeuralForge CLI

Official command-line client for the NeuralForge AI Compute Network.

NeuralForge CLI allows users to contribute idle compute resources, participate in distributed AI training workloads, monitor worker performance, and earn RVN rewards directly from the terminal.

## Features

* Connect any supported machine to the NeuralForge network
* Contribute idle CPU resources to AI training workloads
* Monitor worker status and performance in real time
* View solutions, uptime, and earnings
* Manage multiple workers from a single interface
* Secure authentication and network communication
* Cross-platform support (Linux, macOS, Windows)

---

## Installation

### Linux / macOS

```bash
curl -fsSL https://neuralforge.cc/install.sh | bash
```

### Windows

```powershell
iwr https://neuralforge.cc/install.ps1 | iex
```

### Verify Installation

```bash
neuralforge --version
```

---

## Authentication

Login using your NeuralForge account:

```bash
neuralforge login
```

Follow the authentication instructions displayed in the terminal.

---

## Start a Worker

Launch a local worker and begin contributing compute resources:

```bash
neuralforge start
```

The worker will automatically connect to the network and begin processing available workloads.

---

## Check Worker Status

```bash
neuralforge status
```

Example output:

```text
Worker ID: nf-worker-01
Status: Online
Uptime: 12h 43m
FLOPS: 842
Solutions: 153
Estimated Reward: 0.031 RVN
```

---

## View Earnings

```bash
neuralforge earnings
```

Example output:

```text
Total Earned: 2.843 RVN
Pending: 0.112 RVN
Available: 0.531 RVN
```

---

## Worker Management

List active workers:

```bash
neuralforge workers list
```

Stop a worker:

```bash
neuralforge stop
```

Restart a worker:

```bash
neuralforge restart
```

---

## Configuration

Display current configuration:

```bash
neuralforge config show
```

Update configuration:

```bash
neuralforge config set maxCpu 80
```

Example:

```bash
neuralforge config set region us-east
```

---

## Security

NeuralForge workers operate within controlled execution environments and only process approved workloads assigned by the network.

The CLI never accesses personal files, browser data, or private user information.

---

## Supported Platforms

| Platform | Supported |
| -------- | --------- |
| Linux    | ✅         |
| macOS    | ✅         |
| Windows  | ✅         |

---

## Documentation

Additional documentation is available at:

https://neuralforge.cc/docs

---

## About NeuralForge

NeuralForge is a distributed AI compute network that transforms idle devices into useful AI training infrastructure.

By contributing compute resources, users help power real AI workloads while earning RVN rewards.

Learn more at:

https://neuralforge.cc

---

## License

MIT License
