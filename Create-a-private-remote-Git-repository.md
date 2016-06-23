### On the remote host:

    BASEPATH="/srv/repositories"
    sudo mkdir -p ${BASEPATH}
    sudo ~/bin/set_permissions_for_shared_directory.sh users ${BASEPATH}

    cd ${BASEPATH}
    git clone --bare git@github.com:yaubi/dotfiles.git
    REPOSITORY_NAME="$(basename !$)"
    REPOSITORY_PATH="${BASEPATH}/$REPOSITORY_NAME"

    echo "Add this remote to you repository clone:"
    echo "    git remote add private ${REPOSITORY_PATH}" 

### On the client side:

    git remote add ananas ananas:${REPOSITORY_PATH}
