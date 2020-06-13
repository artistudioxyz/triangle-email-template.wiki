# Code References
* Clean working svn : `svn st "$Resources" | grep '^?' | sed 's_^?       \(.*\)$_svn add "\1"_g' | sh`
* Checkin : `svn ci -m "branch: messages"`

# References 
* [Wordpress/Subversion](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion) - Wordpress subversion documentation