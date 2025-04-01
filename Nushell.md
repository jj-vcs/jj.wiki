## Gathering the output of jj log as a nushell table

```nushell
def to-group-name [] {
  str replace -ra "[()'\":,;|]" "" |
  str replace -ra '[\.\-\s]' "_"
}

def jj-nu-log [
  --revset (-r): string # The revisions to log
  ...columns: string # The templates defining the columns of the output table
] {
  let columns = $columns | each {
    match $in {
      "description" => "description.lines().join(',')"  # has to be special-cased, because of multi-lines
      _ => $in
    }
  }
  let parser = $columns | each { $"{($in | to-group-name)}" } | str join (char rs)

  ( jj log ...(if $revset != null {[-r $revset]} else {[]})
       --no-graph
       -T $"($columns | str join $"++'(char rs)'++") ++ '\n'"
  ) |
  parse $parser
}
```

Example of use:

```nushell
jj-nu-log -r something change_id description "author.email()" "author.timestamp()" | update author_timestamp {into datetime}
```