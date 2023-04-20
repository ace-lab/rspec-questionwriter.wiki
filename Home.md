Welcome to the rspec-questionwriter wiki!


This is a tool designed to help instructors more rapidly author Faded Parsons Problems for RSpec test writing. For a short walkthrough on how to use this tool, see [Getting Started](https://github.com/ace-lab/rspec-questionwriter/wiki/Getting-Started).

## Important

This script currently only supports systems that:
- have UNIX `cp`, `rm`, `mkdir`, and `patch` commands added to their `$PATH`.
- have Python 3.8+ installed and added to `$PATH`

## Usage
```
usage: python3 -m rsepcFppGen <destination> <application path> <yaml path> [<yaml path 2>] [<yaml path 3>] [...] [<yaml path n>]
```