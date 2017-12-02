The following process is used to update the Nginx configuration for the `tripleawarclub.org` domain and its subdomains:

1. Submit a PR to this repo with the proposed change to _nginx/tripleawarclub.org_.
1. Review and merge the PR.
1. Login to `tripleawarclub.org`.
1. Pull changes from this repo.
    1. If this is the first time you are updating the configuration, clone the repo.
        * `$ mkdir ~/git`
        * `$ cd ~/git`
        * `$ git clone https://github.com/triplea-game/tripleawarclub.org.git`
    1. Pull the latest changes.
        * `$ cd ~/git/tripleawarclub.org`
        * `$ git pull`
1. Review the changes to be applied to ensure the production configuration has not been modified outside of this process.
    * `$ git diff /etc/nginx/sites-available/tripleawarclub.org nginx/tripleawarclub.org`
1. Copy the new configuration.
    * `$ sudo cp nginx/tripleawarclub.org /etc/nginx/sites-available/tripleawarclub.org`
1. Reload the Nginx configuration.
    * `$ sudo systemctl reload nginx`
1. Smoke test the new configuration as needed.
