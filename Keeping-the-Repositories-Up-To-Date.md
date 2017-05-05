From the *official* TTK repository to a *forked* one:
> Use the Pull Request

From a *forked* TTK repository **public** to a remote one:
~~~
git merge public/master
~~~ 
I could try `git pull public` instead.
This is simpler if it works.

Finally, push the change to the server:
~~~
git push origin master
~~~