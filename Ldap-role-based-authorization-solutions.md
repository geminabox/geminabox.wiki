If you would like to have the following features integrated with the gem in a box , then checkout this [repo](https://github.com/wshihadeh/ruby_gems) and this [page](https://medium.com/platform-engineering/hosting-a-private-gem-server-2288249caf77) for more info

1. Protecting upload/delete web requests using ldap authentication.
1. Generating API keys for the users.
1. Protecting api call using ldap authentication or api keys.
1. Manage users in three groups admin, maintainer and developer.
   1. developer is the default group and it has only read access.
   1. maintainer allow the users to push and delete their own gems only.
   1. admin allow users to push delete all gems.