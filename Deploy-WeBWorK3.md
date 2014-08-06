(This page is out of date.  Try Install WeBWorK3 instead).

This page explains how to deploy WW3 in a more robust manner than as a standalone app. 

1. Install Ubic, Plack and Starman a perl-based service, and perl webservers.
    
    `````
    cpanm Ubic
    cpanm Ubic::Service::Plack
    cpanm Plack::Handler::Starman
    ````

    or use another manner to install perl modules.

2. Configure ubic.  

    ````
    sudo ubic-admin setup
    ````

    all of the standard configurations should be fine. 

3. Save the following to `/etc/ubic/service/ww-dancer`

    ````
    use parent qw(Ubic::Service::Plack);

    __PACKAGE__->new(
        server => 'Starman',
        app => '/opt/webwork/webwork2/webwork3/bin/app.pl',
        port => 8888,
        user => 'www-data',
        group => 'wwdata',
        ubic_log => '/var/log/webwork/ubic.log',
        stdout   => '/var/log/webwork/stdout.log',
        stderr   => '/var/log/webwork/stderr.log',
     );
    ````     

    Make appropriate changes for your system.  Important are the app location, port on which you want to run the perl dancer application and the user that you want to run the application as.

    Also, make sure that the log locations are writeable by www-data (or the wwdata group).  

4. Change the session type for dancer

   Dancer comes standard using the simple session, however they do not persist.  One alternative is the YAML session. Comment out the session: 'simple' line in either `/opt/webwork/webwork2/webwork3/environments/development.yml` or `/opt/webwork/webwork2/webwork3/environments/production.yml` (whichever is used) and add YAML.  It should look like:

    ````
    # use the simple session
    # session: "Simple" 

    # use a YAML session
    session: "YAML"
    session_dir: "/tmp/dancer-sessions"
    ````

    and of course the session directory can be changed to other options. 

4. Add all webwork libraries to the PERL5LIB variable.  Add the following line to the file `/etc/environment`

    ````
    PERL5LIB="/opt/webwork/webwork2/webwork3/lib:/opt/webwork/webwork2/lib:/opt/webwork/pg/lib"
    ````

    or again make sure to use your location for webwork.  Note: putting this line in /etc/environment gives the variable $PERL5LIB to all users as you will be running the service as www-data.  

5. Start the ww-dancer service:

    ````
    sudo ubic start ww-dancer
    ````

6. Check to see that it is running

    ````
    sudo ubic status
    ````
    and you should see the line `ww-dancer		running`  

7. If not, there will be errors in either `/var/log/webwork/ubic.log` or `/var/log/webwork/stderr.log`.  