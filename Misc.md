# Misc

#### How to change the creator on a paper:

```ruby
p = Paper.find(PAPER_ID)
u = User.find(USER_ID)
p.assignments.where(role: p.journal.creator_role).first.update(user: u)
```

  
