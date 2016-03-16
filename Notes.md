SnipTuck
tucklist -- the terminal command
* tuck - add a text snippet to Tuck EverListing
* tucl - list (search) for keywords
* tucm - return more matches for previous tucl, no options are given, it just returns more

Tuck EverListing -- the website and data store
The website lets you organize, group, finess, view, and edit your snippets.
It is also the visible face of the backing store of data.
You can create workgroups and add people to them, and share snippets with people on your team.
You can mark a snippet as global, and share it with world+dog.

Snippet manager
Keep all your code snippets and notes
Categorize by language, framework
Make a Mac service to add snippet to website with right click
Add `snipit` terminal command that will add last command to snippets, (suite allows looking through bash history)
Slack? As source? As destination?
Introspects all bash additions for existence of a git repo, so users who `snip` the command `php artisan serve` while in a directory that is under source control for the project `MarketGarden` will also have the project name added as a searchable tag.

If multiple commands start with the same word, they can be automatically grouped into a `command suite`. This can be shown in an outline view, so users can look for all those `php artisan` commands or `./manage` python commands in one convenient place.

Another database: Cassandra (when you need fast random writes to existing data)

Maybe Solr database. Read limitations of Haystack with xapian. 

"... there's no direct support in most search engines for document-level security, at least not in Solr. If you need fine-graned permissions on documents, then you'll have to handle that outside of the search engine." <- this seems like a deal-breaker, almost.

Maybe use xapian as the database to do "elastic searches". Haystack is a django module that uses Solr, Elsasticsearch, Whoosh or Xapian. 

DigitalOcean does NOT have a one-click-app for any of the xapian stuff, so will need to roll my own on Ubuntu?

Maybe will need several data structures/databases, though if going to implement the 'outline view' for command suites.

info about python CLI: http://nvie.com/posts/writing-a-cli-in-python-in-under-60-seconds/

Also, pragprog.com has a newer version of "building awesome command-line apps in Ruby", but not sure if writing in more than one language is advisable.
