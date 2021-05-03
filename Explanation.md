# Whats vulnerable?
Git hooks are a way for code to be executed on a machine when a git commit is pushed. This feature is incredibly useful for administrators but is dangerous. While this vulnerability was technically by design it was found to be often badly documented leading to people enabling it without proper warning to it's dangerousness. However despite being an intended feature of gitea it was a severe enough issue it warranted a proper CVE. Of course to exploit git hooks a user must have their account have git hooks enabled. By default only site administrators have this enabled. So even if no normal user has this feature enabled, if an administrators account is compromised it can lead to full contorl of the host machine easily.

# Exploiting this vulnerability
Simply adding a git hook from your user account called post-receive that runs a bash script initiating a reverse shell to your kali box.
![Example from Podalirius](https://podalirius.net/articles/exploiting-cve-2020-14144-gitea-authenticated-remote-code-execution/post_receive_hook.png)
Then whenever you commit to that repository the git hook will be run and a reverse listener will be started. This session will also be authenticated as the `git` user who has total control over the gitea services.

# Mitigating this vulnerability
## Updating
While this is an intended feature in gitea version 1.13 and beyond there is a much more clear warning about the dangerousness and exploitability of it.
## Least privilege
As always only give user the minimum amount of permissions needed to accomplish a task. No user should need to run a git hook except maybe a site admin but even then they should have some sort of secure access like SSH already so it isn't necessary in the majority of cases.
## 2FA
As I said before if an account with Git Hook ability is compromised then this exploit will happen, so to prevent compromise make user accounts with this feature use two factor authentication for added security. 