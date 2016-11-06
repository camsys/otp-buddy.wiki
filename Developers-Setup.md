# Prerequisites

* Ruby Version 2.3.1
* Rails Version 4.2.6

# Setup

1. clone the repository
2. bundle install
3. configure database.yml and run db:setup
4. edit application.yml.sample to provide your own Google Places API Key and Mail Settings
5. run rake settings:update to create settings defaults
6. rails s to run the server
7. go to <Your URL>/settings to tweak the default settings

