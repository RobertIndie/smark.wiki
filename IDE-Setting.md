# For VSCode

## Code format setting

1. Install extension: [Xaver: Clang-Format](https://github.com/xaverh/vscode-clang-format-provider)

2. For Ubuntu: install clang-format

search clang-format with below command first:
```
sudo apt-cache search clang-format
```
Install which version you want to install such as:
```
sudo apt-get install clang-format-9
```

3. In ./vscode/settings.json, set:
```json
"clang-format.executable": "/usr/bin/clang-format-9"
```
You can use `whereis clang-format-9` to locate your clang-format executable.



