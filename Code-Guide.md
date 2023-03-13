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