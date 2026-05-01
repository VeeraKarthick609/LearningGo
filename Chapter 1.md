[[README]]

# Setting Up Your Go Environment

This chapter helps in installing Go and understanding Go workspace

## Installation

Download the binaries from Go and install them

```bash
# Download latest Go (check current version at go.dev/dl)
wget https://go.dev/dl/go1.22.2.linux-amd64.tar.gz

# Remove old install & extract
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.22.2.linux-amd64.tar.gz

# Add to PATH — add this to ~/.bashrc or ~/.zshrc
export PATH=$PATH:/usr/local/go/bin

# Reload shell
source ~/.bashrc

# Verify
go version
```


## The Go workspace

For modern go development, the creator can organize their workspace as per their choice. However, while installing third party tools (`packages`) installed via `go install`, there needs to be a single workspace. By default, this workspace is located at `$HOME/go`, where the source codes are present at `$HOME/go/src` and the compiled binaries are at `$HOME/go/bin`. 

It is advisable to explicitly define `GOPATH` and add `$GOPATH/bin` to your executable path. This keeps third-party tools organized in a predictable location regardless of the default.

## The go Command

Go ships with many developer tools like, compiler, code formatter, linter, dependency manager, test runner, etc. 

### i) go run

`go run <filename.go>` is used to run go programs. Go is a compiled a language. Hence, to run a go program, it should compile before executing. Let's try to run a simple go program

```Go

# src/main.go

package main
import "fmt"

func main(){
	fmt.Println("My first Go code!!")
}

```

After saving the file, in your terminal run `go run src/main.go`. You will see the output `My first Go code!!` in the terminal screen. But if you explore the folder, you will not see a binary files (ie) compiled Go file. It is because the `go run` commands, compiles a Go code and saves it in a temporary directory. Once the program execution is completed, the temporary directory is removed automatically by Go hence there are no `.bin` files.

### ii) go build

While writing heavy go programs, we want to build a binary for later use. That's when we need to use `go build <filename.go>`.  For the same Go program `src/main.go`, type `go build src/main.go` in your terminal. 

This will create an executable called main in the **current directory**. Run the binary and you will see `My first Go code!!` printed on  your screen.

By default, the name of the binaries are the same name of the go files you used. To use different names or to store them in a different directories, you need to use the `-o` flag. An example with explanation is given below.

```bash
go build -o first_build src/main.go
```

After this command, a binary named `first_build` will be created in the current directory. To save these binaries in a different directory, specify the path name along with the binary name. 
For example,

```bash
go build -o bin/first_build src/main.go
```

### iii) Go tools

Beyond the built-in commands, Go supports installing external tools written by the community. These are nothing but extra packages written by third-party but can be used in your workspace. To understand it is like downloading packages in Python or installing node modules in JS. Unlike other languages, go does not have a centralized server to host these packages. To install a go tool, you must specify the exact location, from where it can be downloaded. For example  `go install github.com/saivedant169/AegisFlow` . `AegisFlow` is an 
open-source runtime governance for tool-using agents. 

The `go install` command downloads the go code from the source, compiles them and stores it in the specified (or default) go workspace. The compiled binary is stored in `$GOPATH/bin`.  

### iv) Code formatting

Go follows a strict coding format. This enables to read the code efficiently and also reduces developer arguments over formatting choices. The Go development tool include a command, 
`go fmt`, which reformat the code match the standard format. It does things like fixing up
the whitespace for indentation, lining up the fields in a struct, and makes sure
there is proper spacing around operators.

**Semicolon insertion rule**:
 `go fmt` wont fix braces on the wrong line, because of something called as the *semicolon insertion rule*. Go requires semicolon to be added at the end of every statements. But Go developers never do it, because the Go compiler adds semicolon while compiling using a simple rule. 

If the last token before a newline is:
- an identifier
- a basic literal 
- one of the tokens: break, continue, fallthrough, return, ++, --, ), }
Then the lexer always inserts a semicolon after the token.

There’s an enhanced version of go fmt available called goimports that also
cleans up your import statements. It puts them in alphabetical order, removes
unused imports, and attempts to guess any unspecified imports.

To use go imports, try 
```bash
go install golang.org/x/tools/cmd/goimports@latest
```

To use it,

```bash
goimports -l -w .
```

Use `-l` to print the files with incorrect formatting and `-w` to fix those files in-place. 

## Linting and Vetting

Linting and Vetting are tools that help to enforce Go specific coding style, making your code to look like idiomatic Go code. A linter is a tool that tries to ensure your code follows style guidelines. This includes properly naming the variables, formatting error messages, suggesting to add comments wherever required. You can use `golint` as your code linter. `golint` is not always 100% correct, so it is important to review suggestions before implementing them.

To install `golint`,
```bash
go install golang.org/x/lint/golint@latest
```

And to use it,
```bash
golint .
```

Vetting helps to identify non-syntactical mistakes, like passing the wrong number of parameters to formatting methods or assigning values to variables that are never used. To use inbuilt vetting use the command `go vet`. 

---

← [[README]] | Next: [[Chapter 2]] →
