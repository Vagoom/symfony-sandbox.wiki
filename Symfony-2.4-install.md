## # fix permissions:

* rm -rf app/cache
* rm -rf app/logs
* mkdir app/cache
* mkdir app/logs
* setfacl -R -m u:apache:rwX -m u:`whoami`:rwX app/cache app/logs
* setfacl -dR -m u:apache:rwX -m u:`whoami`:rwX app/cache app/logs