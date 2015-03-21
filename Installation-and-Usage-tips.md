## Setup virtualenvwrapper for linux user
on the terminal type
<pre>
$sudo gedit ~/.bashrc</pre>
Then paste the following codes at the bottom of the ~/.bashrc file
<pre>
#setup virtualenv
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source /usr/local/bin/virtualenvwrapper.sh
</pre>
Save the changes then restart the terminal before using the service<br>
##Note
>**Do not change anything else in the ~/.bashrc file !**

##Flask-script
On the usage most common error when you create **TaarifaWaterpoints schemas**<br> is due to a missing Flask-script. The error look like this<br>
<pre>
  File "manage.py", line 5, in <module>
    from flask.ext.script import Manager
ImportError: No module named flask.ext.script
</pre>
Solution is to install Flask-script
<pre>
$ sudo pip install Flask-Script
</pre>
##Note
>**It is best to be sudo on each Taarifa installation activity<br>
>Unless you got an error saying that you can not perform the action when your sudo<br>
>Most of the time bower install command does not require sudo**
