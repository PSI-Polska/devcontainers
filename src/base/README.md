# BASE Image

`Dev Container` with general purpose tooling

```shell
docker pull ghcr.io/psi-polska/devcontainers/base
```

## Selected features

* editors (`vim`, `nano`)
* file archivers (`zip`, `tar`)
* network utilities (e.g.: `ping`, `telnet`, `curl`, `wget`)
* [ansible](https://docs.ansible.com/ansible/latest/index.html): automation for remote systems management with
    * [ansible-lint](https://ansible.readthedocs.io/projects/lint/): best practices checker
* [argocd](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd/): ArgoCD CLI with
    * command line completion
* [docker](https://docs.docker.com/reference/cli/docker/): Docker CLI
* [git](https://git-scm.com/): distributed version control system
* [glab](https://github.com/gl-cli/glab): GitLab CLI with
    * [orbit](https://docs.gitlab.com/orbit/): GitLab Orbit CLI (with `orbit_cli_auto_run` and `orbit_cli_auto_download` enabled)
* [helm](https://helm.sh/): Kubernetes package manager with
    * command line completion
* [kubectl](https://kubernetes.io/docs/reference/kubectl/): Kubernetes CLI with
    * command line completion
    * `k` alias
    * extensions and tools: 
        [krew](https://krew.sigs.k8s.io/), 
        [neat](https://github.com/itaysk/kubectl-neat), 
        [kubeseal](https://github.com/bitnami-labs/sealed-secrets)
* [mc](https://midnight-commander.org/): Midnight Commander `:-)`
* [node.js](https://nodejs.org/en), [npm](https://www.npmjs.com/), [angular CLI](https://angular.io/cli)
* [nvm](https://github.com/nvm-sh/nvm): node.js environment manager

    ```shell
    ## Example calls
    # list versions available locally
    nvm ls --no-alias
    # show current node.js version
    nvm current
    # switch to given node.js version
    nvm use 16
    ```

* [python](https://www.python.org/): programming language with
    * extensions: 
        [pip](https://pypi.org/project/pip/), 
        [venv](https://docs.python.org/3/library/venv.html)
* [trivy](https://trivy.dev/): vulnerability scanner
* [velero](https://velero.io/): backup and restore for Kubernetes resources with
    * command line completion
    * `v` alias
