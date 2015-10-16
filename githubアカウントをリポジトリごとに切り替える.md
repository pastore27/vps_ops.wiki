```
% ssh-keygen -f ~/.ssh/github/pastore27/github-pastore27-vps-ops
% cat ~/.ssh/config
Host github-pastore27-vps-ops
  HostName github.com
  User git
  IdentityFile ~/.ssh/github/pastore27/github-pastore27-vps-ops
% cd リポジトリ
% git config user.name "pastore27"
% git config user.email "〇〇@gmail.com"
% git remote set-url origin git@github-pastore27-vps-ops:pastore27/vps_ops.git
```