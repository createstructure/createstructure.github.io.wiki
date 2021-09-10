## Use it
> Remeber that you previously need [these](#requirements).

### Use the REST/API

Run a web request to: [https://www.castellanidavide.it/other/rest/product/create_priority.php](https://www.castellanidavide.it/other/rest/product/create_priority.php)
It needs this json as POST argument:
```
{
  "token": "<Your_GitHub_token>",
  "username": "<Your_GitHub_username>",
  "answers": {
    "name": "<The_new_repo_name>",
    "template": "<The_template_to_use(eg. default or Owner/repo-template)>", # Remember that if you use your own template, the repo must to be private
    "descr": "<Short_description>",
    "prefix": "<The_prefix_of_the_repo>", # If you are not interested to use a prefix, leave this string empty ""
    "private": <If_the_repo_is_private(true/false)>,
    "isOrg": <If_you_want_your_repo_in_an_organization(true/false)>,
    "org": "<Name_of_the_org>", # This is necessary only if "isOrg" = true
    "team": "<The_name_of_the_team>"
  }
}
```

### Use the Android app
[Android app](https://play.google.com/store/apps/details?id=it.castellanidavide.createstructure.createstructure)

In the future there will be other methods to create the repository.
