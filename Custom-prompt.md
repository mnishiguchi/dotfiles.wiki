For some reason, `__git_ps1` won't work when variables are used.

```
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

# Custom prompt
source ~/.git-prompt.sh
# PS1='[\u@\h \W$(__git_ps1 " (%s)")]\$ '
# PS1="$BROWN\u$END_COLOR@$GREEN\h$END_COLOR:$LIGHT_BLUE\w$END_COLOR$GRAY$(__git_ps1)\n\$ "
# PS1="$BROWN\u$END_COLOR@$LIGHT_BLUE\h$END_COLOR:$GREEN\w$END_COLOR$LIGHT_GRAY $(__git_ps1)\n\$ "
PS1='\[\e[1;33m\]\u\[\e[0m\]@\[\e[1;34m\]\h\[\e[0m\]:\[\e[1;32m\]\w\[\e[0m\]\[\e[0;37m\]$(__git_ps1)\n\$ '
```