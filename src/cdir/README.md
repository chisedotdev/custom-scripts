# CDIR

**CDIR** is a simple Bash script to quickly create a structured folder layout for a machine, useful for CTFs or pentesting labs.

---

## Features

* Creates a main folder for a machine.  
* Adds subdirectories: `flags`, `post`, `pre`, `loots`.  
* Adds enumeration subfolders: `enum/nmap`, `enum/fuzz`.  

---

## Usage

```
./cdir <machine_name>
```

**Example:**

```
./cdir HackTheBoxMachine
```

This will create:

```
HackTheBoxMachine/
├── flags/
├── post/
├── pre/
├── loots/
└── enum/
    ├── nmap/
    └── fuzz/
```

---

## Requirements

* Bash shell  

---

## Notes

* Exits if no machine name is provided.  
* Works on Linux/macOS with standard Bash commands.  