## Fabric

File: [fabfile.py](https://github.com/coursereviews/coursereviews/blob/master/fabfile.py)

Documentation: [fabfile.org](http://www.fabfile.org/)

### List Databases

```sh
# Only databases beginning with "middcourses"
$ fab list_databases

# All databases
$ fab list_databases middcourses_only=false
```

Run from the command line to list all PostgreSQL databases beginning with "middcourses".
This is the default since the `fab capture_db` command prefixes the downloaded database with
"middcourses-". Useful to see the downloaded databases to set one and test the development
environment with the production database.