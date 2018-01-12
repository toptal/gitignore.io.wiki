### Here are some advanced command line improvements for gitignore.io

#### Command by [@git2samus](https://github.com/git2samus)
```sh
function gi() (
    gi_args=()
    for arg; do
        if [[ $arg = -- ]]; then
            curl_args=("${gi_args[@]}")
            gi_args=()
        else
            gi_args+=("$arg")
        fi
    done
    IFS=,
    curl "${curl_args[@]}" http://gitignore.io/api/"${gi_args[*]}"
)

```

  > this allows invocations as the previous but also permits passing arguments to curl like: gi --proxy somewhere:8080 -- linux python

#### Command by [@git2samus](https://github.com/git2samus)

```sh
if hash curl; then
    curl "${curl_args[@]}" http://gitignore.io/api/"${gi_args[*]}"
elif hash wget; then
    wget -O- "${curl_args[@]}" http://gitignore.io/api/"${gi_args[*]}"
else
    echo "please install curl or wget to run this command" >&2
    exit 1
fi
```

  > Adds a check to see if curl or wget is installed.

#### Command by [@GeorgeErickson](https://github.com/GeorgeErickson)
```sh
function gi { curl http://www.gitignore.io/api/"$(IFS=, ; echo "$*")"; }
```
  > Bash one-liner


#### Command by [@ SantoshSrinivas79](https://github.com/SantoshSrinivas79)
```sh
function gi
  curl -L -s https://www.gitignore.io/api/$argv;
end
```

  > Create a file for the function using vim ~/.config/fish/functions/gi.fish and enter the below code

#### Command from [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh/blob/master/plugins/gitignore/gitignore.plugin.zsh)
```zsh
function gi() { curl -sL https://www.gitignore.io/api/$@ ;}

_gitignoreio_get_command_list() {
  curl -sL https://www.gitignore.io/api/list | tr "," "\n"
}

_gitignoreio () {
  compset -P '*,'
  compadd -S '' `_gitignoreio_get_command_list`
}

compdef _gitignoreio gi
```

  > Provides completion for zsh

#### Command from [@Phoenix09](https://github.com/Phoenix09)
```sh
git config --global alias.ignore '!gi() { IFS=","; curl -L -s "https://www.gitignore.io/api/$*" | tee .gitignore;}; gi'
```

  > Improved git alias  
  > `tee` to `.gitignore` and accept multiple parameters