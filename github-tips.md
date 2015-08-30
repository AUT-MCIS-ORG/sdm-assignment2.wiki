# Changing from https to ssh connection, or vice versa
https://help.github.com/articles/changing-a-remote-s-url/

    git remote -v
    # Verify new remote URL
    # origin  git@github.com:USERNAME/OTHERREPOSITORY.git (fetch)
    # origin  git@github.com:USERNAME/OTHERREPOSITORY.git (push)

    git remote set-url origin git@github.com:AUT-MCIS-ORG/sdm-assignment2.git
    git remote set-url origin https://github.com/AUT-MCIS-ORG/sdm-assignment2.git

    git remote -v