Intro
------------------
This graphs shows the complicated relationships.  Things like locations, settings, achievements, etc ... are all more straightforward. 

![WW DB Graph](http://webwork.maa.org/w/images/5/55/Wwdbteam.png)

I'm mostly trying to follow the stuff we did at Ann Arbor (within reason).  I'm not sure if I should try to add teams or not, since this is already a pretty big change. 

Note:  I say database structure, but its really the object laer.  The objects in here don't have to be implemented in mysql.  In the future they could be saved in some other kind of database. That being said, they are being designed with a relational database in mind.  

Questions: 

1) Sets currently have a many to one relationiship with course.  Does this need to be many to many? 
2) Is UNSIGNED INT big enough for ids?  It goes up to 4294967295. 


---------
Represents an achievement record containing data for an achievement. 
```
	    achievement_id            => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    course_id                 => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    name                      => { type=>"TEXT" },
	    description               => { type=>"TEXT" },
	    tags                      => { type=>"TEXT" },
	    points                    => { type=>"INT"  },
	    test                      => { type=>"TEXT" },
	    icon                      => { type=>"TEXT" },
	    category                  => { type=>"TEXT" },
	    enabled                   => { type=>"INT"  },
	    max_counter               => { type=>"INT"  },
	    number                    => { type=>"INT NOT NULL" },
```

WeBWorK::DB::Record::Course
-----------------
This represents a course.  
```
	    course_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp         => { type=>"TIMESTAMP" },
	    course_name       => { type=>"INT UNSIGNED", key=>1},
            start_date        => { type=>"BIGINT" },
	    end_date          => { type=>"BIGINT" },
            status            => { type=>"INT" },
            description       => { type=>"TEXT"},
	    state             => { type=>"INT"},
	    tags              => { type=>"TEXT" },
```

WeBWorK::DB::Record::Depths;
----------
This represents a depths record. 
use base WeBWorK::DB::Record;
```
	    depths_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp         => { type=>"TIMESTAMP" },
	    md5               => { type=>"CHAR(33) NOT NULL", key=>1 },
	    depth             => { type=>"SMALLINT" },
```

WeBWorK::DB::Record::GlobalUserAchievement
-------------------
This represents global achievement data for a user.  It has a zero or one to one relationship with User
```
	    global_user_achievement_id    => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                     => { type=>"TIMESTAMP" },
	    user_id                       => { type=>"INT UNSIGNED UNSIGNED NOT NULL", key=>1 },
	    achievement_points            => { type=>"INT" },
	    next_level_points             => { type=>"INT" },
	    level_achievement_id          => { type=>"INT UNSIGNED" },
	    frozen_hash                   => { type=>"VARCHAR(1024)" },
	    facebooker                    => { type=>"INT" },
```

WeBWorK::DB::Record::Key;
-----------------------
This is a record in the Key database. 
```
	    key_id      => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp   => { type=>"TIMESTAMP" },
	    user_id     => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    key         => { type=>"TEXT" },
```

WeBWorK::DB::Record::Locations;
----------------------
This is a location entry.  
```
	    location_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp         => { type=>"TIMESTAMP" },
	    location_name     => { type=>"TEXT", key=>1 },
	    description       => { type=>"TEXT" },
```

WeBWorK::DB::Record::LocationAddresses;
-----------------------------
This is a location address.  It is has a many to one relationship with Locations
```
	    location_address_id     => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp               => { type=>"TIMESTAMP" },
	    location_id             => { type=>"INT UNSIGNED NOT NULL", key=> 1 },
	    ip_mask                 => { type=>"VARCHAR(255)", key=> 1 },
```

WeBWorK::DB::Record::Password;
-----------------------
This is a password entry.  It has a one to one relationship with User
```
	    password_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp           => { type=>"TIMESTAMP" },
	    user_id             => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    password            => { type=>"TEXT" },
```

WeBWorK::DB::Record::PastAnswer;
--------------------------
This represents a past answer.  It has a many to one relationship with UserProblemVersion
```
	    past_answer_id            => {   type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" }, 
	    user_problem_version_id   => { type=>"INT UNSIGNED NOT NULL", key=>1},	
	    team_id                   => { type=>"INT UNSIGNED NOT NULL", key=>1},
	    source_file               => { type=>"TEXT"},
	    problem_seed              => { type=>"INT" },
	    status                    => { type=>"FLOAT" },
	    num_correct               => { type=>"INT" },
	    num_incorrect             => { type=>"INT" },
	    scores                    => { type=>"TINYTEXT"}, 
	    answer_string             => { type=>"VARCHAR(5012)"},
	    comment_string            => { type=>"VARCHAR(5012)"},    
```

WeBWorK::DB::Record::Permission;
------------
This is a permission.
```
	    permission_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp           => { type=>"TIMESTAMP" },
	    permission_name     => { type=>"TINYBLOB NOT NULL", key=>1 },
            description         => { type=>"TEXT" },
```

WeBWorK::DB::Record::PermissionLevel;
-----------
This is a permission level.  It is a many to many relationship with UserCourse and Permission entries. 
```
	    permission_level_id   => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp             => { type=>"TIMESTAMP" },
	    user_course_id        => { type=>"INT UNSIGNED NOT NULL", key=>1 },
            permission_id         => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    permission            => { type=>"INT" },
```

WeBWorK::DB::Record::Problem;
------------------
This represents a problem. Note, this is a more abstract version of Problem than is currently in the system.  This is more like an arbitrary problem from the library, unconnected to a Set/ProblemPool

```
	    problem_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp          => { type=>"TIMESTAMP" },
            problem_name       => { type=>"TEXT" },
            description        => { type=>"TEXT" },
	    source_file        => { type=>"TEXT" },
	    tags               => { type =>"TEXT" },
```

WeBWorK::DB::Record::ProblemPool;
---------------------
This is a problem pool record.  It contains Problems, but, by itself, is not connected to a set.  It is course specific, and has a many to one relationship with Course. 
```
	    problem_pool_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp               => { type=>"TIMESTAMP" },
            course_id               => { type=>"INT UNSIGNED NOT NULL", key=>1},
	    problem_pool_name       => { type =>"TEXT" },
            description             => {type =>"TEXT"},
            tags                    => {type=>"TEXT"}
```

WeBWorK::DB::Record::ProblemPoolProblem 
----------------
This represents a problem in a problem pool.  It is a many to many relationship between Problem and ProblemPool. 
```
	    problem_pool_problem_id      => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                    => { type=>"TIMESTAMP" },
	    problem_pool_id              => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    problem_id                   => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    max_attempts                 => { type=>"INT" },
```

WeBWorK::DB::Record::Set;
---------------------
Represents data for a set.  Has a many to one relationship with Course.  
```
	    set_id                    => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    course_id                 => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    set_name                  => { type=>"TEXT"},
	    set_header                => { type=>"TEXT" },
	    hardcopy_header           => { type=>"TEXT" },
	    open_date                 => { type=>"BIGINT" },
	    due_date                  => { type=>"BIGINT" },
	    answer_date               => { type=>"BIGINT" },
	    visible                   => { type=>"INT" },
	    enable_reduced_scoring    => { type=>"INT" },
	    assignment_type           => { type=>"TEXT" },
	    description               => { type=>"TEXT" },
	    tags                      => { type=>"TEXT" },
	    restricted_release	      => { type=>"TEXT" },
	    restricted_status	      => { type=>"FLOAT" },
	    hide_hint                 => { type=>"INT" },
```

WeBWorK::DB::Record::SetGateway;
--------------------
This holds information for a gateway set.  It has a one or zero to one relationship with Set.  (Gateway sets will have this extra information joined on to their set data). 
```
	    set_gateway_id            => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    set_id                    => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    attempts_per_version      => { type=>"INT" },
	    time_interval             => { type=>"INT" },
	    versions_per_interval     => { type=>"INT" },
	    version_time_limit        => { type=>"INT" },
	    version_creation_time     => { type=>"BIGINT" },
	    problem_randorder         => { type=>"INT" },
	    version_last_attempt_time => { type=>"BIGINT" },
	    problems_per_page         => { type=>"INT" },
	    hide_score                => { type=>"ENUM('N','Y','BeforeAnswerDate')" },
	    hide_score_by_problem     => { type=>"ENUM('N','Y')" },
	    hide_work                 => { type=>"ENUM('N','Y','BeforeAnswerDate')" },
	    time_limit_cap            => { type=>"ENUM('0','1')" },
	    restrict_ip               => { type=>"ENUM('No','RestrictTo','DenyFrom') DEFAULT 'No'" },
	    relax_restrict_ip         => { type=>"ENUM('No','AfterAnswerDate','AfterVersionAnswerDate') DEFAULT 'No'" },
	    restricted_login_proctor  => { type=>"ENUM('No','Yes')" },
```

WeBWorK::DB::Record::SetLocations;
------------------------
Represents a valid location for a set.  Is a many to many relationship between Set and Locations
```
	    set_location_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp               => { type=>"TIMESTAMP" },
	    set_id                  => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    location_id             => { type=>"INT UNSIGNED NOT NULL", key=>1 },
```


WeBWorK::DB::Record::SetProblemPool;
--------------------------
This is a problem pool record associated to a particular set.  It is a many to many relationship between Set and ProblemPool.  It is envisioned that every set will be made up of ProblemPools, although many will consist of only one problem. 

```
	    set_problem_pool_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                   => { type=>"TIMESTAMP" },
	    set_id                      => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    problem_pool_id             => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    problem_number              => { type=>"INT UNSIGNED NOT NULL" },
	    value                       => { type=>"INT" }, 
            flags                       => { type=>"TEXT"},
```

WeBWorK::DB::Record::Setting;
-----------------------
Represents a course setting. Has a many to one relationship with Course
```
	    setting_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp          => { type=>"TIMESTAMP" },
            course_id          => {type=>"INT UNSIGNED NOT NULL", key=>1 },
	    name               => { type=>"VARCHAR(255) NOT NULL" },
	    value              => { type=>"TEXT" },
```
WeBWorK::DB::Record::Team;
-----------------
Represents a team in a course.  All users have to be part of teams before they can be assigned sets, however every user will be associated to a unique team of one.   It has a many to one relationship with course. 
```
	    team_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp     => { type=>"TIMESTAMP" },
	    course_id     => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    status        => { type=>"TEXT" },
	    section       => { type=>"TEXT" },
	    recitation    => { type=>"TEXT" },
	    comment       => { type=>"TEXT" },
```

WeBWorK::DB::Record::TeamProblem;
-----------
Represents team data for a particular problem. (Note teams can be just one user.) Is a many to many relationship between User and ProblemPoolSet.  Note this represents the team data for a particular ProblemPool in a particular set.  Its not what we usually think of as a TeamProblem since it can't be used to deliver a problem to a user.  For that it needs to be used to generate a particular version.  We expect that many TeamProblems will only have one version.  
```
	    team_problem_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp               => { type=>"TIMESTAMP" },
	    team_id                 => { type=>"INT UNSIGNED NOT NULL", key=>1 },
            problem_pool_set_id     => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    flags                   => { type=>"TEXT" },
```

WeBWorK::DB::Record::TeamProblemVersion;
-------------------
This represents a particular version of a problem.  In particular it is created from a ProblemPool when TeamProblem is used to generate a specific version.  It represents a one to many relationship between Version and TeamProblem and contains a ProblemPoolProblem
```
	    team_problem_version_id     => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                   => { type=>"TIMESTAMP" },
	    version_id                  => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    team_problem_id             => { type=>"INT UNSIGNED NOT NULL", key=>1 },
            problem_pool_problem_id     => { type=>"INT UNSIGNED NOT NULL"},
	    problem_seed                => { type=>"INT" },
	    status                      => { type=>"FLOAT" },
	    attempted                   => { type=>"INT" },
	    last_answer                 => { type=>"TEXT" },
	    num_correct                 => { type=>"INT" },
	    num_incorrect               => { type=>"INT" },
	    sub_status                  => { type=>"FLOAT" }
```

WeBWorK::DB::Record::TeamSet;
-------------------
Represents team data for a set (remembering that teams can have only one user).  It represents a many to many relationship between Team and Set.  Note, this is not what is traditionally UserSet.  This would need to be used to generate a version before it can be delivered to a student.  In particular we expect many TeamSets to only have one associated Version. 
```
	    team_set_id               => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCRMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    team_id                   => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    set_id                    => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    set_header                => { type=>"TEXT" },
	    hardcopy_header           => { type=>"TEXT" },
	    open_date                 => { type=>"BIGINT" },
	    due_date                  => { type=>"BIGINT" },
	    answer_date               => { type=>"BIGINT" },
	    visible                   => { type=>"INT" },
	    enable_reduced_scoring    => { type=>"INT" },
	    restricted_release	      => { type=>"TEXT" },
	    restricted_status	      => { type=>"FLOAT" },
	    hide_hint                 => { type=>"INT" },
```

WeBWorK::DB::Record::TeamSetGateway 
---------------------
represents the gateway portion from the team set table.  This has a one or zero to one relationship with TeamSet and is meant to be joined with TeamSet for gateway type sets. 
```
	    team_set_gateway_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    team_set_id               => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    attempts_per_version      => { type=>"INT" },
	    time_interval             => { type=>"INT" },
	    versions_per_interval     => { type=>"INT" },
	    version_time_limit        => { type=>"INT" },
	    version_creation_time     => { type=>"BIGINT" },
	    problem_randorder         => { type=>"INT" },
	    version_last_attempt_time => { type=>"BIGINT" },
	    problems_per_page         => { type=>"INT" },
	    hide_score                => { type=>"ENUM('N','Y','BeforeAnswerDate')" },
	    hide_score_by_problem     => { type=>"ENUM('N','Y')" },
	    hide_work                 => { type=>"ENUM('N','Y','BeforeAnswerDate')" },
	    time_limit_cap            => { type=>"ENUM('0','1')" },
	    restrict_ip               => { type=>"ENUM('No','RestrictTo','DenyFrom')" },
	    relax_restrict_ip         => { type=>"ENUM('No','AfterAnswerDate','AfterVersionAnswerDate')" },
	    restricted_login_proctor  => { type=>"ENUM('No','Yes')" },
```

WeBWorK::DB::Record::TeamSetLocations 
---------------
Represents a valid location for a TeamSet.  It represents a many to many relationship between TeamSet and Locations
```
	    team_set_location_id        => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                   => { type=>"TIMESTAMP" },
	    team_set_id                 => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    location_id                 => { type=>"INT UNSIGNED NOT NULL", key=>1 },
```

WeBWorK::DB::Record::TeamSetVersion;
------------------
Represents a particular version of a teams set.  This is what actually gets delivered to a student.  It represents a one to one relationship between TeamSet and Version. 
```
	    team_set_version_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    team_set_id               => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    version_id                => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    open_date                 => { type=>"BIGINT" },
	    due_date                  => { type=>"BIGINT" },
	    answer_date               => { type=>"BIGINT" },
	    visible                   => { type=>"INT" },
```

WeBWorK::DB::Record::User;
----------------
Represents a user.  This user is course independent (although in practice we are a bit of a ways off from that.)  Also, this is a little different from before in that Users dont get assigned sets.  Users are part of teams, which get assigned sets.  
```
	    user_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp     => { type=>"TIMESTAMP" },
            # Note having a non-INT UNSIGNED key field here makes the index slower.  This will need to be search
            # at log in time, though
	    user_name     => { type=>"TINYBLOB NOT NULL", key=>1 },
	    first_name    => { type=>"TEXT" },
	    last_name     => { type=>"TEXT" },
	    email_address => { type=>"TEXT" },
	    student_id    => { type=>"TEXT" },
	    tags          => { type=>"TEXT" },
```

package WeBWorK::DB::Record::UserAchievement;
---------------------------
Represents user data for an achievement.  It represents a many to many relationship between UserCourse and Achievement.
```
	    user_achievement_id       => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp                 => { type=>"TIMESTAMP" },
	    user_course_id            => { type=>"INT UNSIGNED", key=>1 },
	    achievement_id            => { type=>"INT UNSIGNED", key=>1 },
	    earned                    => { type=>"INT" },
	    counter                   => { type=>"INT" },
	    frozen_hash               => { type=>"VARCHAR(1024)" },
```

WeBWorK::DB::Record::UserCourse;
-----------------
Represents a user in a course.  This represents a many to one relationship between User and Course.  Note: This is not used for set assignment purposes, but for course administration and grading.   
```
	    user_course_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCRMENT", key=>1},
	    timestamp         => { type=>"TIMESTAMP" },
	    user_id           => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    course_id         => { type=>"INT UNSIGNED NOT NULL", key=>1 },
            # This is a convenience id of the singleton team associated to this user. 
            singleton_team_id => { type=>"INT UNSIGNED NOT NULL"}
	    status        => { type=>"TEXT" },
	    section       => { type=>"TEXT" },
	    recitation    => { type=>"TEXT" },
	    comment => { type=>"TEXT" },
	    tags => { type=>"TEXT" },
```

WeBWorK::DB::Record::UserTeam;
-----------------
Represents a user in a team.  It represents a many to many relationship between User and Team. 
```
	    user_team_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCRMENT", key=>1},
	    timestamp         => { type=>"TIMESTAMP" },
	    user_id           => { type=>"INT UNSIGNED NOT NULL", key=>1 },
	    team_id         => { type=>"INT UNSIGNED NOT NULL", key=>1 },
```

WeBWorK::DB::Record::Version;
-------------------
Represents a version.  Provides a link between versioned problems and sets.  In particular version_id plays the same role as the old psvn.  Given a version id you can get the UserSetVersion and its associated UserProblemVersions.  
```
	    version_id         => { type=>"INT UNSIGNED UNIQUE NOT NULL AUTO_INCRMENT", key=>1},
	    timestamp  => { type=>"TIMESTAMP" },
	    version_number => {type=>"INT" },
```