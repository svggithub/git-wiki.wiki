
Welcome to the git-wiki wiki!

# Example :  Table 

| Command | Description | Full Example | Sample Output |
| --- | --- | --- | --- |
| git --version | Display the version of git installed | `git --version`| `git version 2.35.1.windows.2` | 
| git status | List all new or modified files |`git status ` |
| git diff | Show file differences that haven't been staged | `Comamnd Here ` |

# Example : Image Insert

| Copy and Paste  or Drag and Drop the image where you want 
| or Press Image Button and give URL
> ![tinygit](https://user-images.githubusercontent.com/25331971/212438834-59481802-5f37-4db3-814f-9afa5966c6fe.png)

# Example : Collapsed Section 
<details><summary>CLICK ME</summary>
<p>

#### We can hide anything, even code!

```ruby
   puts "Hello World"
```

</p>
</details>

# Example : Creating and Highlighting code blocks

```
function test() {
  console.log("notice the blank line before this function?");
}
```

## Fenced code blocks
Example to : Syntax Highlight Ruby code 

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

Example to :  Syntax Highlight shell code 

```shell
#!/bin/bash

while true;
do
   read -erp " Is this Gov Cloud Account ? " yn
   case $yn in
      [yY]* ) GOV_CLOUD="yes"; break;;
      [nN]* ) GOV_CLOUD="no"; break;;
      *) echo " Please enter a valid answer";;
    esac
done
```

# Example : Create a Diagram

Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

# Example : Autolinked references and URLs
GitHub automatically creates links from standard URLs.

Visit https://github.com

www.memoralbums.com

# Example :  Task List
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:

# Example : Permalink to a code snippet
Refer GitHub Docs for steps.


