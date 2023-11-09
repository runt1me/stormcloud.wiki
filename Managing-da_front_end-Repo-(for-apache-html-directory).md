To sync the current instance of `/var/www/html` with Github (specifically, the https://github.com/EccentricKnight/da_front_end repo), run the following command on `apps.darkage.io` as root:

`scgitsync "<optional commit message>"`

This will copy the contents of `/var/www/html` to the git repository (hosted on `apps.darkage.io` in a subdirectory of `/root`) and commit and push the contents to the remote github repo. If you don't provide a commit message, it will use a default one about copying the `/var/www/html` directory over for the current date.