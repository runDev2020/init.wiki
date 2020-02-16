//--github
ssh-keygen -t rsa -b 4096 -C "emailXX@gmail.com"
//copy-to-clipBoard in :MacOS Sierra
clip < ~/.ssh/id_rsa.pub

//clone-with-key
ssh-agent bash -c 'ssh-add /somewhere/yourkey; git clone git@github.com:user/project.git'
ssh-agent bash -c "ssh-add 'P:\dev-pathP\my-git\key-my-git\rsa4096\id_rsa'; git clone git@gitlab.com:reposXX/submit.git"
//or-clone-with-git2.3+
GIT_SSH_COMMAND='ssh -i private_key_file' git clone user@host:repo.git
GIT_SSH_COMMAND="ssh -i 'P:\dev-pathP\my-git\key-my-git\rsa4096\id_rsa'" git clone git@gitlab.com:reposXX/submit.git
GIT_SSH_COMMAND="ssh -i 'P:\dev-pathP\my-git\key-my-git\rsa4096\id_rsa'" git clone git@github.com:reposXX/p-y62t2-db.git
//pull
GIT_SSH_COMMAND="ssh -i 'P:\dev-pathP\my-git\key-my-git\rsa4096\id_rsa'" git pull
//push
GIT_SSH_COMMAND="ssh -i 'P:\dev-pathP\my-git\key-my-git\rsa4096\id_rsa'" git push

ssh -T git@github.com

git remote set-url origin git@github.com:username/your-repository.git
git commit -am "Update README.md"
git push

//--gitlab(default=2048)
ssh-keygen -t ed25519 -C "emailXX@gmail.com"