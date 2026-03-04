### TLDR

Prepare frappe_docker development setup locally and open in VS Code.

```shell
git clone https://github.com/frappe/frappe_docker --depth=1 my-project
cd my-project
rm -rf $(ls -A | grep -Ev "development|devcontainer-example") .git
mv devcontainer-example .devcontainer
mv development/vscode-example development/.vscode
code .
```

Re-open in VS Code Devcontainer and execute to install frappe version 16 development setup:

```shell
echo "[]" > apps-example.json
./installer.py --frappe-branch=version-16
```

Wait for the script to complete, enter the `frappe-bench` directory and execute `bench start` to start development.


```shell
cd frappe-bench
bench start
```

Open: `http://development.localhost:8000` to access site. Username is `Administrator` and password is `admin`.

### Prerequisites

- Linux (Ubuntu latest LTS)
- Docker (`curl -fsSL https://get.docker.com | bash`)
- [Post docker installation steps](https://docs.docker.com/engine/install/linux-postinstall)
- [VS Code](https://code.visualstudio.com/docs/setup/linux)
- [VS Code Devcontainer Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

### Clone frappe_docker and reopen in devcontainer

https://github.com/castlecraft/custom_containers/assets/1040161/e612ee37-0b69-441f-a2d7-6ccfa055b0c7

### Create frappe-bench

Use custom `apps.json` with `./installer.py -j apps.json`

https://github.com/castlecraft/custom_containers/assets/1040161/0fdc5573-350e-470f-9a32-cf582e986896

### Start bench and open site

https://github.com/castlecraft/custom_containers/assets/1040161/4109ab10-6789-4237-be42-1e6e746f63b2

### Stop Devcontainers

Stop devcontainers gracefully to avoid any corruption.

https://github.com/castlecraft/custom_containers/assets/1040161/254c7d00-00d4-4b34-9d4b-38ccb6b62f91
