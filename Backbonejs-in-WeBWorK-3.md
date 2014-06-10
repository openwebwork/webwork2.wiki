#Backbonejs in WeBWorK3

## What is Backbonejs?

[Backbone.js](http://backbonejs.org/) is a javascript library that gives complicated web apps (like WeBWorK 3) some structure for both the data as well as the views (UI).  Additionally, backbonejs provides a simple mechanism for keeping your data in sync with the server.  The three important classes that backbonejs provides is the Model, Collection, and Views.  We'll cover these in depth here using WeBWorK3 code. 

###Backbone Model

A backbone model is a javascript class to handle the fields/methods for single datum (this is in contrast to collections with multiple instances of the same datatype). As an example, here's the code for the [User](https://github.com/openwebwork/webwork2/blob/ww3/webwork3/public/js/models/User.js) model.

```
define(['backbone', 'underscore','config'], function(Backbone, _, config){
    var User = Backbone.Model.extend({
        initialize: function (model){
            this.changingAttributes = {};
        },
        defaults:{
            first_name: "",
            last_name: "",
            student_id: "",
            user_id: "",
            email_address: "",
            permission: 0, //student
            status: "C", //enrolled
            section: "",
            recitation: "",
            comment: ""
        },
        validation: { 
            user_id: {pattern: "loginname"},
            email_address: {pattern: "email", required: false}
        }, 
        idAttribute: "_id",
        url: function () {
            return config.urlPrefix + "courses/" + config.courseSettings.course_id + "/users/" + this.get("user_id");
        },
        toCSVString: function (){
            var self = this;
            return (config.userProps.map(function(prop){return self.get(prop.shortName);})).join(",") + "\n";
        }
    });
    return User;
});
```

First, the model is wrapped in code starting `define` which is module definition (see [Requirejs in WeBWork 3]() for more information on this.)

The line 
```
 var User = Backbone.Model.extend({
```
is how Backbone inherits from an existing class, in this case, [Backbone.Model](http://backbonejs.org/#Model).  The `extend` method is part of [underscore.js](http://underscore.js), an extremely helpful set of utilities for manipulating data in javascript.  

The next method in the User class is `initialize`.  This is a constructor method.  In this, we use the field `changingAttributes` to keep track of changes to an individual user mainly for the reporting of changes upon a save.  

The `defaults` field are the defaults when a User object is created when doing `new User()`.  

The `validation` field is needed for the [Backbone.Validation]() plugin to Backbone for handling validation of a user.  

The `idAttribute` field is used to store something unique in the model's `id` field.  See [the Backbonejs documentation](http://backbonejs.org/#Model-idAttribute) for more information on this. In this case, we are using the `_id` field of a user, which is sent from the server as the user_id field, which is unique in the database.  In addition, Backbone determines is a User object is new or existing based on it's `id` field.  If one creates a User from scratch on the client the field `_id` won't exist yet, so it is assumed to be new.  When [save()](http://backbonejs.org/#Model-save) is called on a user, a POST will be made to the server.  If the user already exists (it had been retrieved from the server), a PUT will be made when `.save()` is called. 

The `url` method is used to communicate with the server.  In this case, the route will be `WEBWORK3_PREFIX/courses/:course_id/users/:user_id`.  If a fetch is made on a user, then GET will be called to this route, if `.save()` is called then either PUT or POST is called as explained in the paragraph above and if `.destroy()` is called, then a DELETE is called.  This is a wonderful part of Backbone in that once the url is set and the routes are created [see the information on Perl Dancer in WeBWorK 3]() then Backbone handles all of the sending of messages back and forth to the server.  

Lastly, the `toCSVString` method creates a comma-separated string for a user.  This is used when the classlist is exported via a CSV file.   
