Find your file set:

```ruby
file_set = FileSet.find 'PID'
```

Find your user:

```ruby
user = User.find(CRITERIA)
```

Create an actor:

```ruby
actor = Hyrax::Actors::FileSetActor.new(file_set, user)
```

Create the file:

```ruby
file = Hyrax::UploadedFile.create( file: 'PATH_TO_FILE', user_id: user.id)
```
Update the file:

```ruby
actor.update_content(file.file)
```

Done!