###  Instructions for installing WeBWorK3 (Peter Staab's new UI )

*  Use git to pull the branch with new features from Peter Staab's github account
   *  cd ..../webwork/webwork2/
   *  git remote add pstaab   http://github.com/pstaabp/webwork2.git
   *  git fetch pstaab
   *  git branch -t features/new-ui pstaab/features/new-ui
   *  git checkout features/new-ui
   *  git pull
*  Install Dancer and it's dependencies
   * (sudo) cpan Template  -- (uses gcc-4.2 to compile)
   * cpan Dancer::Plugin::Database
   * cpan Dancer -- install Dancer
* Configure Dancer
   * webwork2/webwork3/environment/development.yml 
   *  Addition
       * webwork_dir: /opt/webwork/webwork2   -- define toplevel webwork directory
   *  Replacement
       * plugins:Database:password: "password"  -- replace password with the webworkWrite password for mysql
* Configure proxy on apache so that it communicates with Dancer
* Permissions
   * set chmod 777 webwork2/logs/debug.log -- so that both Dancer and apache can write to log
   * if this is a brand new installation there are other permissions that need to be set on webwork2 directories
* Start Dancer
   * cd .../webwork2/webwork3/bin
   * perl -I/opt/webwork/webwork2/lib  -I/opt/webwork/pg/lib app.pl  -- pass library locations




### # Initial issues for WeBWorK3 (Oct 5, 2013)