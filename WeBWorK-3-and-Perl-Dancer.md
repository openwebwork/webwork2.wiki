#WeBWorK 3 and Perl Dancer

This explain in further depth how [perl dancer](perldancer.org) is used in the WeBWorK 3 project.  Perl Dancer is a perl-based library to make developing web applications simpler.  

##Perl Dancer and Routes

Although not required, we have decided to use a [RESTful API](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api) in that the URL is in the form of an object in webwork.  For a WeBWorK example, a user with name jdoe will have  the URL /users/jdoe   The problem set named HW1 in course math1 is /courses/math1/sets/HW1

In addition, each routes has one or more verbs associated with the http requests. The verbs are write (POST), read (GET), update (PUT), and delete (DEL).  

If you want to create, read, update or delete the set in the course math1, the routes are

```
POST /courses/math1/sets/HW1
GET /courses/math1/sets/HW1
PUT /courses/math1/sets/HW1
DELETE /courses/math1/sets/HW1
```

Dancer uses the terms "post", "get", "put", and "del" (since delete is a reserved word) for these verbs and the headers are written:

```
post '/courses/:course_id/sets/:set_id' => sub {  };
get '/courses/:course_id/sets/:set_id' => sub {  };
put '/courses/:course_id/sets/:set_id' => sub {  };
del '/courses/:course_id/sets/:set_id' => sub {  };
```

Where the terms `:course_id` and `:set_id` are called tokens and anything will match theses (except a "/"). In the route, `/courses/math1/sets/HW1` will set the token :course_id to "math1" and :set_id to "HW1".  These can be accessed via the `params` variable.  For example:
```
params->{set_id} # returns "HW1"
```

###Details of a Dancer route

Let's dive into the details of a dancer route.  We'll start with the post (CREATE), which creates a new homework set in the course. Here's the entire route and below we'll go through this line by line. 

```
post '/courses/:course_id/sets/:set_id' => sub {
    checkPermissions(10);

    # call validator directly instead

    send_error("The set name must only contain A-Za-z0-9_-.",403) if (params->{set_id} !~ /^[\w\_.-]+$/); 

    send_error("The set name: " . param('set_id'). " already exists.",404) if (vars->{db}->existsGlobalSet(param('set_id')));

    my $set = vars->{db}->newGlobalSet();
    for my $key (@set_props) {
        $set->{$key} = params->{$key} if defined(params->{$key});
    }

    vars->{db}->addGlobalSet($set);

    for my $user(@{params->{assigned_users}}){
        addUserSet($user,params->{set_id});
    }

    addGlobalProblems(params->{set_id},params->{problems});
    addUserProblems(params->{set_id},params->{problems},params->{assigned_users});

    

    my $returnSet = convertObjectToHash($set);

    my @globalProblems = vars->{db}->getAllGlobalProblems(params->{set_id});
    $returnSet->{assigned_users} = params->{assigned_users};
    $returnSet->{problems} = convertArrayOfObjectsToHash(\@globalProblems);
    $returnSet->{_id} = params->{set_id};

    return $returnSet;


};
```

####Line by Line Analysis of this route

```
checkPermissions(10);
```
This method is in `Routes::Authentication` to check the permissions.  The number indicates the level of the user (10=instructor) that can access the route. 

```
send_error("The set name must only contain A-Za-z0-9_-.",403) if (params->{set_id} !~ /^[\w\_.-]+$/);
```
This checks if the set name has the right form.  If not, send a [403 error](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) indicating a forbidden error.  This can then be handled from the client in an appropriate manner.  

```
send_error("The set name: " . param('set_id'). " already exists.",404) if (vars->{db}->existsGlobalSet(param('set_id')));
```
This checks if the set name already exists.  If so, it sends a 404 error.  

```
my $set = vars->{db}->newGlobalSet();
for my $key (@set_props) {
    $set->{$key} = params->{$key} if defined(params->{$key});
}
```

This creates a new global problem set and sets the fields that were sent via the POST.  The `@set_props` is defined at the top of this file to ensure that only known properties are attempted to be set.  

Also, the `vars->{db}` is where the reference to the database is stored.  All methods on the database object are located in the [DB.pm file](https://github.com/openwebwork/webwork2/blob/master/lib/WeBWorK/DB.pm)

```
vars->{db}->addGlobalSet($set);
```
Adds the set created and defined above to the database.  

```
for my $user(@{params->{assigned_users}}){
    addUserSet($user,params->{set_id});
}
```
The users that are assigned to the set are contained in parameter `assigned_users` (an array of login names or user_id's).   This creates (adds) a UserSet for each user.  

```
addGlobalProblems(params->{set_id},params->{problems});
addUserProblems(params->{set_id},params->{problems},params->{assigned_users});
```
These are defined in [Utils::ProblemSets](https://github.com/openwebwork/webwork2/blob/ww3/webwork3/lib/Utils/ProblemSets.pm) and adds both Global and User problems.  The problems are in the array `params->{problems}`. 

```
my $returnSet = convertObjectToHash($set);
```
This converts the object in the problem set `$set` to a hash.  This method is defined in [Utils::Convert](https://github.com/openwebwork/webwork2/blob/ww3/webwork3/lib/Utils/Convert.pm)


###Adding the Course Environment to a route