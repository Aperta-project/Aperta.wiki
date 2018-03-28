# Seeds maintenance

Seeds are needed by QA, developers and PMs to save time in testing out
standard, common use case scenarios without going through an entire
workflow every time. 

  

## TL;DR

run "bin/update\_data". That should take care of most changes. If you're
adding something weird, read on . . .

## Guide to updating seeds for devs

Seeds have become very difficult to maintain manually due to the
complexity of the app. 

1.  rake db:rollback STEP=1   \#If you already ran your migration(s),
    roll them back first (otherwise skip this step)
2.  rake db:drop            *           \#This is required so that
    unintended changes don't get into the database snapshot*
3.  rake db:create                    \#Create your recently destroyed
    database
4.  rake db:schema:load          \#Load the schema
5.  rake db:data:load                \#This loads the latest seeding
    environment. This is the same as rake db:seed
6.  rake db:migrate                   \#The new migration to update the
    seeds
7.  &lt;INSERT YOUR COMMAND HERE&gt;  \# this is where you run any
    additional commands, rake tasks, etc that make data modifications
    that you want to be dumped to seeds
8.  rake db:data:dump             \#This saves a snapshot of the current
    state of the database into data.yml. Commit and enjoy.

## PR checklist

1.  Add -` [ ] If I created a migration, I updated the base data.yml seeds file to the PR checklist`

## QA/PM: Request an updated seed environment

QA and PM's can make the seed environment more robust by tweaking a
virtual machine on the PLOS network to suit their needs.

1.  Notify a PLOS dev that you plan to update the seeds so they can pull
    down the freshest version of the repo for you
2.  Go to 10.136.104.163:6001 and setup the environment to your liking
3.  Notify the PLOS dev again so that the state of the database can be
    saved and pushed up to the repo.

 

There is also the ability to save specific seeding "scenarios" See
data\_seeder.rake for more information on updating specific seeding data
into scenarios
