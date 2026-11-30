---
lat:
  external-sources:
    qemu:
      repo: https://github.com/qemu/qemu
      commit: 84f07211cc5b4fc6a371559bf8a5de4fb068e648
      strategy: fetch
    edk2:
      repo: https://github.com/tianocore/edk2
      commit: b7a715f7c03c45c6b4575bf88596bfd79658b8ce
      strategy: fetch
    libvirt:
      repo: https://gitlab.com/libvirt/libvirt
      commit: 82125398774535f2b172ed08981a28696ceda2ea
      strategy: fetch
    codex:
      repo: https://github.com/openai/codex
      commit: 63aee5e957e825b273f662e38a0b06331c5c6ff7
      strategy: fetch
    freerdp:
      repo: https://github.com/FreeRDP/FreeRDP
      commit: 9ffb78fc6db8bd540ef85434d2b1b41656a2b4a7
      strategy: fetch
    ghostty:
      repo: https://github.com/ghostty-org/ghostty
      commit: 83fb95624b0439ee660c2679b43b38c8b63769cd
      strategy: fetch
---
This graph describes why each port exists in the local overlay and how it differs from the default MacPorts tree.

- [[ports]] — Inventory and per-port design notes
- [[commits]] — Repository commit scope and message requirements
- [[style]] — How comments, Lat sections and commit messages are written
