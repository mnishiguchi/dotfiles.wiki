- [git-prompt.sh](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh)
- [git-completion.bash](https://github.com/bobthecow/git-flow-completion/wiki/Install-Bash-git-completion)
- https://stackoverflow.com/questions/5379986/why-doesnt-my-bash-prompt-update
- [`GIT_PS1_SHOWDIRTYSTATE=1`](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh#L38)

```bash
# ANSI codes
BLACK="\[\e[0;30m\]"
RED="\[\e[0;31m\]"
GREEN="\[\e[0;32m\]"
BROWN="\[\e[0;33m\]"
BLUE="\[\e[0;34m\]"
PURPLE="\[\e[0;35m\]"
CYAN="\[\e[0;36m\]"
LIGHT_GRAY="\[\e[0;37m\]"
DARK_GRAY="\[\e[1;30m\]"
LIGHT_RED="\[\e[1;31m\]"
LIGHT_GREEN="\[\e[1;32m\]"
YELLOW="\[\e[1;33m\]"
LIGHT_BLUE="\[\e[1;34m\]"
LIGHT_PURPLE="\[\e[1;35m\]"
LIGHT_CYAN="\[\e[1;36m\]"
WHITE="\[\e[1;37m\]"
END_COLOR="\[\e[0m\]"

source ~/.git-prompt.sh
[ -f /usr/local/etc/bash_completion ] && . /usr/local/etc/bash_completion
GIT_PS1_SHOWDIRTYSTATE=1
PS1="${YELLOW}\u${END_COLOR}@${LIGHT_BLUE}\h${END_COLOR}:${LIGHT_GREEN}\w${END_COLOR}${LIGHT_GRAY}\$(__git_ps1)\n\$ "
# PS1="${YELLOW}\u${END_COLOR}:${LIGHT_CYAN}\w${END_COLOR}${LIGHT_GRAY}\$(__git_ps1)\$ "
```