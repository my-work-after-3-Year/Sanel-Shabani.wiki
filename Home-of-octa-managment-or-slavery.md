Welcome to the Sanel-Shabani wiki!
version
git version 2.54.0
Temporarily overriding HOME='/home/runner/work/_temp/58ad99ab-f106-4f6a-a4b3-0dd7197970d7' before making global git config changes
Adding repository directory to the temporary git global config as a safe directory
/usr/bin/git config --global --add safe.directory /home/runner/work/EUSURVEY/EUSURVEY
Removing SSH command configuration
/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
Removing HTTP extra header
/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
Removing includeIf entries pointing to credentials config files
/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
includeif.gitdir:/home/runner/work/EUSURVEY/EUSURVEY/.git.path
includeif.gitdir:/home/runner/work/EUSURVEY/EUSURVEY/.git/worktrees/*.path
includeif.gitdir:/github/workspace/.git.path
includeif.gitdir:/github/workspace/.git/worktrees/*.path
/usr/bin/git config --local --get-all includeif.gitdir:/home/runner/work/EUSURVEY/EUSURVEY/.git.path
/home/runner/work/_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --unset includeif.gitdir:/home/runner/work/EUSURVEY/EUSURVEY/.git.path /home/runner/work/_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --get-all includeif.gitdir:/home/runner/work/EUSURVEY/EUSURVEY/.git/worktrees/*.path
/home/runner/work/_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --unset includeif.gitdir:/home/runner/work/EUSURVEY/EUSURVEY/.git/worktrees/*.path /home/runner/work/_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --get-all includeif.gitdir:/github/workspace/.git.path
/github/runner_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --unset includeif.gitdir:/github/workspace/.git.path /github/runner_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --get-all includeif.gitdir:/github/workspace/.git/worktrees/*.path
/github/runner_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git config --local --unset includeif.gitdir:/github/workspace/.git/worktrees/*.path /github/runner_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config
/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
Removing credentials config '/home/runner/work/_temp/git-credentials-4fa13800-729a-4bf2-b04a-5b28ac204d5f.config'
0s
Cleaning up orphan processes
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)