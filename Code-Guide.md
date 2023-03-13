Here you going to see all information about internal packages. This is a documentation about how to use it.

# Git

## git_controller

### GetCurrentBrach
Returns the branch name. 

```go
package name

import 	git_controller "github.com/Minnek-Digital-Studio/cominnek/controllers/git"

func main() {
   current := git_controller.GetCurrentBranch()
}
```
### GetTicketNumber
Returns the ticket number based on the branch name. This means if your branch's name is `feat/TR-2` the ticket number will be `TR-2` 

```go
package name

import 	git_controller "github.com/Minnek-Digital-Studio/cominnek/controllers/git"

func main() {
   ticket := git_controller.GetTicketNumber()
}
```

### CheckChangesFromOrigin
Returns a `true` if you are not up to update with remote branch.

```go
package name

import 	git_controller "github.com/Minnek-Digital-Studio/cominnek/controllers/git"

func main() {
    if git_controller.CheckChangesFromOrigin() {
        println("There are changes from origin.")
    }
}
```

## Checkers

### GetChanges
Check if the branch has changed and download the last changes from the origin.

```go
package name

import 	checkers "github.com/Minnek-Digital-Studio/cominnek/pkg/git/Checkers"

func main() {
    checkes.GetChanges(); // this will run `git pull`
}
```