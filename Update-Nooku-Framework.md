To update Nooku Framework, go to scripts/update and run the update script.

    cd scripts/update
    sh update.sh

The script first creates a backup of the custom directories (components, templates, scripts, etc). Then it replaces the content of the entire repository with Nooku Framework. After that it moves the custom files back into the repository.

Custom directories are stored in update.sh in the dirs variable, see example below.

    dirs=(
      "application/admin/component/foobar"
      "application/site/component/foobar"
      "application/component/foobar"
    )

If you add a custom directory, you need to update this list too, otherwise it will be removed on update.