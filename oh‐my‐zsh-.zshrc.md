```shell
echo "---> $HOME/.zshrc"
# If you come from bash you might have to change your $PATH.
# export PATH=$HOME/bin:/usr/local/bin:$PATH

# Path to your oh-my-zsh installation.
export ZSH="/Users/d069924/.oh-my-zsh"

# Set name of the theme to load --- if set to "random", it will
# load a random theme each time oh-my-zsh is loaded, in which case,
# to know which specific one was loaded, run: echo $RANDOM_THEME
# See https://github.com/ohmyzsh/ohmyzsh/wiki/Themes
# ZSH_THEME="3den"
# ZSH_THEME="agnoster"
# ZSH_THEME="avit"
# ZSH_THEME="bira"
# ZSH_THEME="bureau"
# ZSH_THEME="candy"
# ZSH_THEME="kolo"
# ZSH_THEME="norm"
# ZSH_THEME="minimal"
# ZSH_THEME="risto"
# ZSH_THEME="robbyrussellfullpath"
ZSH_THEME="robbyrussell"
export DEFAULT_USER=d069924

# Set list of themes to pick from when loading at random
# Setting this variable when ZSH_THEME=random will cause zsh to load
# a theme from this variable instead of looking in $ZSH/themes/
# If set to an empty array, this variable will have no effect.
# ZSH_THEME_RANDOM_CANDIDATES=( "robbyrussell" "agnoster" )

# Uncomment the following line to use case-sensitive completion.
# CASE_SENSITIVE="true"

# Uncomment the following line to use hyphen-insensitive completion.
# Case-sensitive completion must be off. _ and - will be interchangeable.
# HYPHEN_INSENSITIVE="true"

# Uncomment the following line to disable bi-weekly auto-update checks.
# DISABLE_AUTO_UPDATE="true"

# Uncomment the following line to automatically update without prompting.
# DISABLE_UPDATE_PROMPT="true"

# Uncomment the following line to change how often to auto-update (in days).
# export UPDATE_ZSH_DAYS=13

# Uncomment the following line if pasting URLs and other text is messed up.
# DISABLE_MAGIC_FUNCTIONS="true"

# Uncomment the following line to disable colors in ls.
# DISABLE_LS_COLORS="true"

# Uncomment the following line to disable auto-setting terminal title.
# DISABLE_AUTO_TITLE="true"

# Uncomment the following line to enable command auto-correction.
# ENABLE_CORRECTION="true"

# Uncomment the following line to display red dots whilst waiting for completion.
# Caution: this setting can cause issues with multiline prompts (zsh 5.7.1 and newer seem to work)
# See https://github.com/ohmyzsh/ohmyzsh/issues/5765
# COMPLETION_WAITING_DOTS="true"

# Uncomment the following line if you want to disable marking untracked files
# under VCS as dirty. This makes repository status check for large repositories
# much, much faster.
DISABLE_UNTRACKED_FILES_DIRTY="true"

# Uncomment the following line if you want to change the command execution time
# stamp shown in the history command output.
# You can set one of the optional three formats:
# "mm/dd/yyyy"|"dd.mm.yyyy"|"yyyy-mm-dd"
# or set a custom format using the strftime function format specifications,
# see 'man strftime' for details.
HIST_STAMPS="yyyy-mm-dd"

# Would you like to use another custom folder than $ZSH/custom?
# ZSH_CUSTOM=/path/to/new-custom-folder

# Which plugins would you like to load?
# Standard plugins can be found in $ZSH/plugins/
# Custom plugins may be added to $ZSH_CUSTOM/plugins/
# Example format: plugins=(rails git textmate ruby lighthouse)
# Add wisely, as too many plugins slow down shell startup.
# plugins=(git)

# The `osx` plugin is deprecated and has been renamed to `macos`.
# Please update your .zshrc to use the `macos` plugin instead.

plugins=(
  # docker-compose
  docker
  git
  # git-prompt
  gitignore
  # gradle
  # helm
  # kubectl
  # osx
  macos
  man
  npm # you added this
  zsh-autosuggestions
  zsh-syntax-highlighting
)

echo "---> $HOME/.oh-my-zsh/oh-my-zsh.sh"
source $ZSH/oh-my-zsh.sh
echo "<--- $HOME/.oh-my-zsh/oh-my-zsh.sh"

# User configuration

# export MANPATH="/usr/local/man:$MANPATH"

# You may need to manually set your language environment
# export LANG=en_US.UTF-8

# Preferred editor for local and remote sessions
# if [[ -n $SSH_CONNECTION ]]; then
#   export EDITOR='vim'
# else
#   export EDITOR='mvim'
# fi

# Compilation flags
# export ARCHFLAGS="-arch x86_64"

# Set personal aliases, overriding those provided by oh-my-zsh libs,
# plugins, and themes. Aliases can be placed here, though oh-my-zsh
# users are encouraged to define aliases within the ZSH_CUSTOM folder.
# For a full list of active aliases, run `alias`.
#
# Example aliases
# alias zshconfig="mate ~/.zshrc"
# alias ohmyzsh="mate ~/.oh-my-zsh"

# echo "===> $HOME/Development/github.com/jonmosco/kube-ps1/kube-ps1.sh"
# source "$HOME/Development/github.com/jonmosco/kube-ps1/kube-ps1.sh"
# echo "<=== $HOME/Development/github.com/jonmosco/kube-ps1/kube-ps1.sh"
# export KUBE_PS1_SYMBOL_ENABLE=false
# export KUBE_PS1_CTX_COLOR='yellow'
# PROMPT='$(kube_ps1)'$PROMPT

export CF_DOCKER_PASSWORD=AKCp5ZjpcGYPgAsgHsQVPd954W734qDk5Gomm2NTCd5APfSGURk699qdYDo8UzM3WaWVGiRJR
export DATE_PS1=$(date -u +'%Y-%m-%dT%H-%M-%SZ')
setopt promptsubst
# PS1=$'${(r:$COLUMNS::-:)}'$PS1
# PS1=$'%U${(r:$COLUMNS:: :)}%u'$PS1
# PS1=$'%{\e(0%}${(r:$COLUMNS::q:)}%{\e(B%}'$PS1
# PS1=$'${(r:$COLUMNS::\u2500:)}\n'$PS1          # <--- horizontal line
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
export LOGBACK_TEST_ROOT_LOGGING_LEVEL=OFF

export CATALINA_HOME=/Users/d069924/.sdkman/candidates/tomcat/current
export LDFLAGS="-L/Users/d069924/.nvm/versions/node/v20.18.0/lib"
export CPPFLAGS="-I/Users/d069924/.nvm/versions/node/v20.18.0/include"

export NVM_DIR="$HOME/.nvm"
[ -s "/usr/local/opt/nvm/nvm.sh" ] && \. "/usr/local/opt/nvm/nvm.sh"    # This loads nvm
[ -s "/usr/local/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/usr/local/opt/nvm/etc/bash_completion.d/nvm"    # This loads nvm bash_completion
nvm alias default v20.18.0

# opam configuration
[[ ! -r /Users/d069924/.opam/opam-init/init.zsh ]] || source /Users/d069924/.opam/opam-init/init.zsh  > /dev/null 2> /dev/null
opam switch 4.06.1
opam switch list
echo

SAP_BTP_CLI_AUTOCOMPLETE="/Users/d069924/Library/Application Support/.btp/autocomplete/scripts/sapbtpcli-autocomplete.plugin.zsh" && fpath=("${SAP_BTP_CLI_AUTOCOMPLETE}" $fpath) && autoload -U compinit && compinit && source "${SAP_BTP_CLI_AUTOCOMPLETE}"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion

export PATH="/usr/local/sbin:$PATH"
echo $PATH

#THIS MUST BE AT THE END OF THE FILE FOR SDKMAN TO WORK!!!
export SDKMAN_DIR="$HOME/.sdkman"
[[ -s "$HOME/.sdkman/bin/sdkman-init.sh" ]] && source "$HOME/.sdkman/bin/sdkman-init.sh"
echo
echo "<--- $HOME/.zshrc"
```