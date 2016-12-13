```
alias sl='sails lift'
alias mongo_quizzly='mongod --dbpath mongo/db2'
alias editbash='vim ~/.bash_profile'
alias sbash='source ~/.bash_profile'

alias gsa='git stash apply'
alias gst='git stash'
alias gb='git branch'
alias gc='git commit'
alias gcm='git commit -m'

alias gpush='git push'
alias gpusho='git push origin'
alias gpushc='git push origin con'
alias gpushd='git push origin dev'
alias gpushcd='git push origin con:dev'
alias gpushm='git push origin master'
alias gpushhm='git push heroku master'

alias gpull='git pull'
alias gpullo='git pull origin'
alias gpullc='git pull origin con'
alias gpulld='git pull origin dev'
alias gpullm='git pull origin master'

alias gl='git log'
alias gs='git status'
alias ga='git add'
alias gaa='git add .'
alias gco='git checkout'
alias gcom='git checkout master'
alias gcod='git checkout dev'
alias gcoc='git checkout con'

alias gchrome='/usr/bin/open -a "/Applications/Google Chrome.app"'

alias prod='webpack -p && gaa && gcm "pushing to prod" && gpushm && gpushhm && rm public/bundle.js && rm public/index.html && gaa && gcm "deleting prod files" && gpushm'
alias prod2='webpack -p && gaa && gcm "pushing to prod" && gpushm'
alias prod3='webpack -p && gaa && gcm "pushing to devProd" && gpush origin dev'

alias bu='bower update'

alias rnios='react-native run-ios'
alias rns='react-native start'

alias ns="node server.js"

#--------------------------------------------

[[ -s ~/.bashrc ]] && source ~/.bashrc

export CLICOLOR=1
export LSCOLORS=GxFxCxDxBxegedabagaced

alias subl='/Applications/Sublime\ Text\ 2.app/Contents/SharedSupport/bin/subl'
alias ls='ls -GFh'
alias ll='ls -l'
alias ddu='sh ~/Dropbox/Development/Themes\ WordPress/dobsondev-underscores/ddunderscores-osx.sh'

function git_check {
  local v=$(git rev-parse --abbrev-ref HEAD 2> /dev/null)
  if [[ "$v" == "" ]]; then
    echo "no git"
  else
    echo $v
  fi
}

function prompt {
  local BLACK="\[\033[0;30m\]"
  local BLACKBOLD="\[\033[1;30m\]"
  local RED="\[\033[0;31m\]"
  local REDBOLD="\[\033[1;31m\]"
  local GREEN="\[\033[0;32m\]"
  local GREENBOLD="\[\033[1;32m\]"
  local YELLOW="\[\033[0;33m\]"
  local YELLOWBOLD="\[\033[1;33m\]"
  local BLUE="\[\033[0;34m\]"
  local BLUEBOLD="\[\033[1;34m\]"
  local PURPLE="\[\033[0;35m\]"
  local PURPLEBOLD="\[\033[1;35m\]"
  local CYAN="\[\033[0;36m\]"
  local CYANBOLD="\[\033[1;36m\]"
  local WHITE="\[\033[0;37m\]"
  local WHITEBOLD="\[\033[1;37m\]"
  local RESETCOLOR="\[\e[00m\]"

  export PS1="${PURPLEBOLD}ø $BLUE\W $RESETCOLOR$GREENBOLD\$(git_check HEAD 2> /dev/null) $WHITE[\#] → $RESETCOLOR"
  export PS2=" | → $RESETCOLOR"
}

prompt

# Setting PATH for Python 3.4
# The orginal version is saved in .bash_profile.pysave
PATH="/Library/Frameworks/Python.framework/Versions/3.4/bin:${PATH}"
export PATH
```