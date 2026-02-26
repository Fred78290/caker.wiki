# Cheat Sheet

Quick command reference for common daily operations.

## VM lifecycle (`cakectl`)

- List VMs:
  - `cakectl list`
- Get VM details:
  - `cakectl infos <vm-name>`
- Start / stop / restart:
  - `cakectl start <vm-name>`
  - `cakectl stop <vm-name>`
  - `cakectl restart <vm-name>`
- Launch a new VM:
  - `cakectl launch ...`

## Guest access (`cakectl`)

- Run one command in guest:
  - `cakectl exec <vm-name> -- <command> [args...]`
- Open guest shell:
  - `cakectl sh <vm-name>`
- Wait for IP:
  - `cakectl waitip <vm-name>`

## Images and registry (`cakectl`)

- Image list/info/pull:
  - `cakectl image list <remote>`
  - `cakectl image info <image>`
  - `cakectl image pull <image>`
- Registry auth:
  - `cakectl login <host>`
  - `cakectl logout <host>`
- Push/pull VM images:
  - `cakectl pull <name> <image>`
  - `cakectl push <local-name> <remote-name>`

## Networks (`cakectl`)

- List networks:
  - `cakectl networks list`
- Inspect one network:
  - `cakectl networks infos <network>`
- Create/start/stop:
  - `cakectl networks create ...`
  - `cakectl networks start <network>`
  - `cakectl networks stop <network>`

## Local daemon/admin (`caked`)

- Run daemon command directly:
  - `caked <command> ...`
- Certificates:
  - `caked certificates get`
  - `caked certificates generate`
- Service mode:
  - `caked service ...`

## Useful global options

- `cakectl --connect <address>`
- `cakectl --disable-tls`
- `cakectl --system`
- `caked --log-level <level>`
- `caked --format json`

## Docs links

- Detailed command groups: [Command Summary](Command-Summary)
- Troubleshooting: [Troubleshooting](Troubleshooting)
