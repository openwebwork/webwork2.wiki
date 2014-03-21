################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Achievement;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Achievement - represent a record from the achievement

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(

	    achievement_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    course_id  => { type=>"INT NOT NULL", key=>1 },
	    name                      => { type=>"TEXT" },
	    description               => { type=>"TEXT" },
	    tags                      => { type=>"TEXT" },
	    points                    => { type=>"INT"  },
	    test                      => { type=>"TEXT" },
	    icon                      => { type=>"TEXT" },
	    category                  => { type=>"TEXT" },
	    enabled                   => { type=>"INT"  },
	    max_counter               => { type=>"INT"  },
	    number                    => { type=>"INT NON NULL" },
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Course;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::PastAnswers - Represents a past answer

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(

	    course_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp         => { type=>"INT NOT NULL" },
	    course_name       => { type=>"INT", key=>1},
            start_date        => { type=>"BIGINT" },
	    end_date          => { type=>"BIGINT" },
            status            => { type=>"INT" },
            description       => { type=>"TEXT"},
	    state             => { type=>"INT"},
	    tags              => { type=>"TEXT" },
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Setting.pm,v 1.2 2007/07/22 05:25:17 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Depths;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Depths - represent a record from the depths table.

=cut

use strict;
use warnings;

#use WeBWorK::Utils::DBUpgrade;

BEGIN {
	__PACKAGE__->_fields(
	    depths_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    md5   => { type=>"CHAR(33) NOT NULL", key=>1 },
	    depth => { type=>"SMALLINT" },
	);

}

1;

################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::GlobalUserAchievement;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::GlobalUserAchievement - represent a record from the achievement table

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    global_user_achievement_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_id             => { type=>"INT NOT NULL", key=>1 },
	    achievement_points  => { type=>"INT" },
	    next_level_points   => { type=>"INT" },
	    level_achievement_id => { type=>"TEXT" },
	    # VARCHAR(1024) is only supported by MySQL version 5.0.3 and 
	    # later, but it makes freezing and thawing safer to have 
	    # more available characters
	    frozen_hash         => { type=>"VARCHAR(1024)" },
	    facebooker          => { type=>"INT" },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Key.pm,v 1.10 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Key;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Key - represent a record from the key table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    key_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_id   => { type=>"INT NOT NULL", key=>1 },
	    key       => { type=>"TEXT" },
	    timestamp => { type=>"BIGINT" },
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright ï¿œ 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/bin/readURClassList.pl,v 1.2.2.1 2007/08/13 22:53:39 sh002i Exp $
#
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
#
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################
package WeBWorK::DB::Record::LocationAddresses;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::LocationAddresses - represent a record from the location_addresses table.

=cut

use strict;
use warnings;

BEGIN { 
	__PACKAGE__->_fields(
	    location_address_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    location_id => { type=>"INT NOT NULL", key=> 1 },
	    ip_mask     => { type=>"VARCHAR(255)", key=> 1 },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright ï¿œ 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/bin/readURClassList.pl,v 1.2.2.1 2007/08/13 22:53:39 sh002i Exp $
#
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
#
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################
package WeBWorK::DB::Record::Locations;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Locations - represent a record from the locations table.

=cut

use strict;
use warnings;

BEGIN { 
	__PACKAGE__->_fields(
	    location_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    location_name => { type=>"TEXT", key=>1 },
	    description => { type=>"TEXT" },
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Password.pm,v 1.9 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Password;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Password - represent a record from the password table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    password_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_id  => { type=>"INT NOT NULL", key=>1 },
	    password => { type=>"TEXT" },
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::PastAnswer;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::PastAnswers - Represents a past answer

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    
	    past_answer_id         => {   type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp         => { type=>"INT NOT NULL" }, 
	    user_problem_id   => { type=>"INT NOT NULL", key=>1},	
	    source_file       => { type=>"TEXT"},
	    problem_seed  => { type=>"INT" },
	    status        => { type=>"FLOAT" },
	    num_correct   => { type=>"INT" },
	    num_incorrect => { type=>"INT" },
	    scores            => { type=>"TINYTEXT"}, 
	    answer_string     => { type=>"VARCHAR(5012)"},
	    comment_string    => { type=>"VARCHAR(5012)"},    

	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/PermissionLevel.pm,v 1.10 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::PermissionLevel;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::PermissionLevel - represent a record from the permission
table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    permission_level_id => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_course_id    => { type=>"INT NOT NULL", key=>1 },
	    permission => { type=>"INT" },

	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Problem.pm,v 1.9 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Problem;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Problem - represent a record from the problem table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    problem_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    set_id       => { type=>"INT NOT NULL", key=>1 },
	    problem_number => { type=>"INT NOT NULL" },
	    source_file  => { type=>"TEXT" },
	    value        => { type=>"INT" },
	    max_attempts => { type=>"INT" },
	    # a field for flags relating to this problem  
	    flags => { type =>"TEXT" },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright Â© 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Problem.pm,v 1.9 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::ProblemPool;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::ProblemPool - represent a record from the problem pool table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    problem_pool_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    set_id       => { type=>"INT NOT NULL", key=>1 },
	    problem_number => { type=>"INT NOT NULL" },
	    # a field for flags relating to this problem pool
	    flags => { type =>"TEXT" },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright Â© 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Problem.pm,v 1.9 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::ProblemPoolProblem;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::ProblemPoolProblem - represent a record from the problem pool problem table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    problem_pool_problem_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    problem_pool_id       => { type=>"INT NOT NULL", key=>1 },
	    problem_id       => { type=>"INT NOT NULL", key=>1 },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/ProblemVersion.pm,v 1.2 2007/02/22 01:25:11 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::ProblemVersion;
use base WeBWorK::DB::Record::UserProblem;

=head1 NAME

WeBWorK::DB::Record::ProblemVersion - represent a record from the virtual 
problem_version table.

=cut

use strict;
use warnings;

BEGIN {
	our @ISA;
	my $base = $ISA[0];
	my $field_data = $base->FIELD_DATA;
	my @nonkeyfields = map { $_ => $field_data->{$_} } $base->NONKEYFIELDS;
	__PACKAGE__->_fields(
	    problem_version_id    => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    set_version_id   => { type=>"INT NOT NULL", key=>1 },
	    problem_id    => { type=>"INT NOT NULL", key=>1 },
	    @nonkeyfields,
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright Â© 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::SetGateway;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::SetGateway - A thin table meant to be added to set for gateway sets

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(


	    set_gateway_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    set_id  => { type=>"INT NOT NULL", key=>1 },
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

	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright ï¿œ 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/bin/readURClassList.pl,v 1.2.2.1 2007/08/13 22:53:39 sh002i Exp $
#
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
#
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################
package WeBWorK::DB::Record::SetLocations;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::SetLocations - represent a record from the set_locations table.

=cut

use strict;
use warnings;

BEGIN {
        __PACKAGE__->_fields(
	    set_location_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    set_id      => { type=>"INT NOT NULL", key=>1 },
	    location_id => { type=>"INT NOT NULL", key=>1 },
        );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Set;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Set - represent a record from the set table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(

	    set_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    course_id  => { type=>"INT NOT NULL", key=>1 },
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

	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Setting.pm,v 1.2 2007/07/22 05:25:17 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::Setting;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::Setting - represent a record from the setting table.

=cut

use strict;
use warnings;

use WeBWorK::Utils::DBUpgrade;

BEGIN {
	__PACKAGE__->_fields(
	    setting_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    name  => { type=>"VARCHAR(255) NOT NULL", key=>1 },
	    value => { type=>"TEXT" },
	);
	__PACKAGE__->_initial_records(
		{ name=>"db_version", value=> 3.1415926   # $WeBWorK::Utils::DBUpgrade::THIS_DB_VERSION 
		},
	);
}

1;

################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/SetVersion.pm,v 1.2 2007/02/22 01:25:11 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::SetVersion;
use base WeBWorK::DB::Record::UserSet;

=head1 NAME

WeBWorK::DB::Record::SetVersion - represent a record from the virtual 
set_version table.

=cut

use strict;
use warnings;

BEGIN {
	our @ISA;
	my $base = $ISA[0];
	my $field_data = $base->FIELD_DATA;
	my @nonkeyfields = map { $_ => $field_data->{$_} } $base->NONKEYFIELDS;
	__PACKAGE__->_fields(
	    set_version_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_set_id => { type=>"INT NOT NULL", key=>1 },
	    version_number => { type=>"INT NOT NULL" },
	    @nonkeyfields,
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::UserAchievement;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::UserAchievement - represent a record from the achievement table

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    user_achievement_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_id        => { type=>"INT", key=>1 },
	    achievement_id => { type=>"INT", key=>1 },
	    earned                    => { type=>"INT" },
	    counter                   => { type=>"INT" },
	    # VARCHAR(1024) is only supported by MySQL version 5.0.3 and 
	    # later, but it makes freezing and thawing safer to have 
	    # more available characters
	    frozen_hash               => { type=>"VARCHAR(1024)" },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/Set.pm,v 1.22 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::UserCourse;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::PastAnswers - Represents a past answer

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(

	    user_course_id         => { type=>"INT AUTO_INCREMENT", key=>1},
	    timestamp         => { type=>"INT NOT NULL" },
	    user_id           => { type=>"INT NOT NULL" },
	    course_id         => { type=>"INT NOT NULL" },
	    status        => { type=>"TEXT" },
	    section       => { type=>"TEXT" },
	    recitation    => { type=>"TEXT" },
	    comment       => { type=>"TEXT" },
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/User.pm,v 1.12 2006/10/02 15:04:27 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::User;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::User - represent a record from the user table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    
	    user_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_name       => { type=>"TINYBLOB NOT NULL", key=>1 },
	    first_name    => { type=>"TEXT" },
	    last_name     => { type=>"TEXT" },
	    email_address => { type=>"TEXT" },
	    student_id    => { type=>"TEXT" },
	    tags          => { type=>"TEXT" },
	);
}

sub full_name {
	my ($self) = @_;
	
	my $first = $self->first_name;
	my $last = $self->last_name;
	
	if (defined $first and $first ne "" and defined $last and $last ne "") {
		return "$first $last";
	} elsif (defined $first and $first ne "") {
		return $first;
	} elsif (defined $last and $last ne "") {
		return $last;
	} else {
		return "";
	}
}

# phrase      =  1*word                       ; Sequence of words
# word        =  atom / quoted-string
# atom        =  1*<any CHAR except specials, SPACE and CTLs>
# specials    =  "(" / ")" / "<" / ">" / "@"  ; Must be in quoted-
#             /  "," / ";" / ":" / "\" / <">  ;  string, to use
#             /  "." / "[" / "]"              ;  within a word.
# SPACE       =  <ASCII SP, space>            ; (     40,      32.)
# CTL         =  <any ASCII control           ; (  0- 37,  0.- 31.)
#                 character and DEL>          ; (    177,     127.)
# quoted-string = <"> *(qtext/quoted-pair) <">; Regular qtext or
#                                             ;   quoted chars.
# qtext       =  <any CHAR excepting <">,     ; => may be folded
#                "\" & CR, and including
#                linear-white-space>
# CR          =  <ASCII CR, carriage return>  ; (     15,      13.)
# quoted-pair =  "\" CHAR                     ; may quote any char

sub rfc822_mailbox {
	my ($self) = @_;
	
	my $full_name = $self->full_name;
	my $address = $self->email_address;
	
	if (defined $address and $address ne "") {
		if (defined $full_name and $full_name ne "") {
			# see if we need to quote the phrase
			# (this regex matches CTL, SPACE, and specials)
			if ($full_name =~ /[\0-\037\177 ()<>@,;:\\".\[\]]/) {
				$full_name =~ s/(["\\\r])/\\$1/g; # escape <">, "\", or CR
				$full_name = "\"$full_name\"";
			}
			return "$full_name <$address>";
		} else {
			return $address;
		}
	} else {
		return "";
	}
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/UserProblem.pm,v 1.11 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::UserProblem;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::UserProblem - represent a record from the problem_user
table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(
	    user_problem_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_id       => { type=>"INT NOT NULL", key=>1 },
	    problem_id    => { type=>"INT NOT NULL", key=>1 },
	    source_file   => { type=>"TEXT" },
	    # FIXME i think value should be able to hold decimal values...
	    value         => { type=>"INT" },
	    max_attempts  => { type=>"INT" },
	    problem_seed  => { type=>"INT" },
	    status        => { type=>"FLOAT" },
	    attempted     => { type=>"INT" },
	    last_answer   => { type=>"TEXT" },
	    num_correct   => { type=>"INT" },
	    num_incorrect => { type=>"INT" },
	    sub_status    => { type=>"FLOAT" },    # A subsidiary status used to implement the reduced scoring period
	    #a field for flags which need to be set 
	    flags => { type=>"TEXT" },
	    );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/UserSet.pm,v 1.21 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::UserSetGateway;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::UserSetGateway - represents the gateway portion from the user set table.  This is meant to be joined with UserSet.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(

	    user_set_gateway_id  => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_set_id => { type=>"INT NOT NULL", key=>1 },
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
	);
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright ï¿œ 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/bin/readURClassList.pl,v 1.2.2.1 2007/08/13 22:53:39 sh002i Exp $
#
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
#
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################
package WeBWorK::DB::Record::UserSetLocations;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::UserSetLocations - represent a record from the set_locations_user table.

=cut

use strict;
use warnings;

BEGIN {
        __PACKAGE__->_fields(
	    user_set_location_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_set_id     => { type=>"INT NOT NULL", key=>1 },
	    location_id => { type=>"INT NOT NULL", key=>1 },
        );
}

1;
################################################################################
# WeBWorK Online Homework Delivery System
# Copyright © 2000-2007 The WeBWorK Project, http://openwebwork.sf.net/
# $CVSHeader: webwork2/lib/WeBWorK/DB/Record/UserSet.pm,v 1.21 2007/08/13 22:59:57 sh002i Exp $
# 
# This program is free software; you can redistribute it and/or modify it under
# the terms of either: (a) the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version, or (b) the "Artistic License" which comes with this package.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See either the GNU General Public License or the
# Artistic License for more details.
################################################################################

package WeBWorK::DB::Record::UserSet;
use base WeBWorK::DB::Record;

=head1 NAME

WeBWorK::DB::Record::UserSet - represent a record from the set_user table.

=cut

use strict;
use warnings;

BEGIN {
	__PACKAGE__->_fields(

	    user_set_id         => { type=>"INT UNIQUE NOT NULL AUTO_INCRMENT", key=>1},
	    timestamp  => { type=>"INT NOT NULL" },
	    user_id                   => { type=>"INT NOT NULL", key=>1 },
	    set_id                    => { type=>"INT NOT NULL", key=>1 },
	    psvn                      => { type=>"INT UNIQUE NOT NULL AUTO_INCREMENT" },
	    set_header                => { type=>"TEXT" },
	    hardcopy_header           => { type=>"TEXT" },
	    open_date                 => { type=>"BIGINT" },
	    due_date                  => { type=>"BIGINT" },
	    answer_date               => { type=>"BIGINT" },
	    visible                   => { type=>"INT" },
	    enable_reduced_scoring    => { type=>"INT" },
	    assignment_type           => { type=>"TEXT" },
	    description               => { type=>"TEXT" },
	    restricted_release	      => { type=>"TEXT" },
	    restricted_status	      => { type=>"FLOAT" },
	    hide_hint                 => { type=>"INT" },
	);
}

1;