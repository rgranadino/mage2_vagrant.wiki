Followed

https://help.github.com/articles/creating-an-access-token-for-command-line-use/
https://mage2.pro/t/topic/743

to create
~/.composer/auth.json

{
    "github-oauth": {
        "github.com": "<your GitHub key>"
    }
    ,"http-basic": {
        "repo.magento.com": {
			"username": "<your public Magento Connect key>",
			"password": "<your private Magento Connect key>"
    }
}