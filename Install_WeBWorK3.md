###  Instructions for installing WeBWorK3 (Peter Staab's new UI )

*  Use git to pull the branch with new features from Peter Staab's github account
   *  cd ..../webwork/webwork2/
   *  `git remote add pstaab   http://github.com/pstaabp/webwork2.git` -- add Peter's github as remote pstaab
   *  `git fetch pstaab`   -- update data from Peter's github
   *  `git branch -t features/new-ui pstaab/features/new-ui`  -- create a local branch which tracks Peter's repo
   *  `git checkout features/new-ui`   -- checkout this local branch
   *  `git pull`                       -- get recent updates (probably not needed this first time)
*  Install Dancer and it's dependencies
   * (sudo) `cpan Template`  -- (uses gcc-4.2 to compile -- this caused problems on the Mac)
        *  Fix:  create a link  in /usr/bin   gcc-4.2 ----> gcc 
   * `cpan Dancer::Plugin::Database`
   *  possibly   cpan Find::File::Rule ?
   * `cpan Dancer` -- install Dancer
* Configure Dancer
   * cd .../webwork2/webwork3/environments/
   * `cp development.yml.dist  development.yml`
   * Edit file: `webwork2/webwork3/environment/development.yml` 
     *  Replacements
         * `webwork_dir: /opt/webwork/webwork2`     -- define toplevel webwork directory
         * `plugins:Database:password: "password"`  -- replace password with the webworkWrite password for mysql
 
* Configure proxy on apache so that it communicates with Dancer
    * Make sure the mod_proxy and mod_proxy_http are installed and enabled for apache (not commented out).
        * In the httpd.conf file -- the locations of the .so files may vary.
            * `LoadModule proxy_module ( modules/mod_proxy.so)`
            * `LoadModule proxy_http_module (modules/mod_proxy_http.so )`
        * or use a2enmod  or symlinks to enable these modules (e.g. in ubuntu)
    * Add this to webwork2/conf/webwork.apache2-config   just after the <Perl>... </Perl> section:
    * These lines are in webwork.apache2-config.dist where they are commented out.
  
```
  ProxyPass /webwork3 http://localhost:3000
  ProxyPassReverse /webwork3 http://localhost:3000
  <Proxy *>
      Order allow,deny
      Allow from all
  </Proxy>
```
* Permissions
   * cd .../logs
   * `chmod 777 debug.log` -- so that both Dancer and apache can write to log
   * if this is a brand new installation there are other permissions that need to be set on webwork2 directories
* Restart apache and webwork
* Start Dancer from command line and run it in background
   * cd .../webwork2/webwork3/bin
   * `perl -I/opt/webwork/webwork2/lib  -I/opt/webwork/pg/lib app.pl`  -- pass library locations
   * (or run  the .../webwork2/bin/startDancer script if the library locations are correct in that script)
   * (or run as a background script `(perl -I/opt/webwork/webwork2/lib  -I/opt/webwork/pg/lib app.pl &)`
   * Sample Output : 
```
[23094]  core @0.000015> 
loading Dancer::Handler::Standalone handler in /Volumes/WW_test/opt/local/lib/perl5/site_perl/5.12.3/Dancer/Handler.pm l. 45
[23094]  core @0.000281> loading handler 'Dancer::Handler::Standalone' in /Volumes/WW_test/opt/local/lib/perl5/site_perl/5.12.3/Dancer.pm l. 483
>> Dancer 1.3118 server 23094 listening on http://0.0.0.0:3000
>> Dancer::Plugin::Database::Core (0.04)
>> Dancer::Plugin::Database::Core::Handle (0.02)
>> Dancer::Plugin::Database (2.08)
>> Dancer::Plugin::Ajax (1.00)
  == Entering the development dance floor ...
```
Keep this window open to see error messages from Dancer.  Use control-C to end the job and close
Dancer, unless you have set Dancer up as a background job.
* Tests:
   * (assuming running on local host)
   * localhost:3000   
       * should return error page 
       * messages should appear in the window running dancer
       * means Dancer is running
   * localhost/webwork3 
       * should give the same error page signed by Dancer 
       * messages should appear in the window running dancer
       * Proxy redirect to Dancer works
   * localhost/webwork2   -- choose your course -- everything will work perfectly!!!!


* Report issues using "Bugs"  button in new-ui
=== What could possibly go wrong? ===
* I have a request to install CPAN module Path::Class

