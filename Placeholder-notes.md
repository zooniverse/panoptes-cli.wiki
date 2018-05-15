**Command to update metadata:**

https://drive.google.com/file/d/1jZ1mT7Ed-FvQfJL7U2tJDbUATPq_FdMz/view?usp=sharing


**Command to link subjects to a new subject set:**

cat subjects2link.csv | xargs panoptes subject-set add-subjects 15193

**Command to pull credited names:**

from panoptes_client import User

--> use this if you only know the login
for user in User.where(login='camallen'):
    print user.login
    print user.credited_name

--> use this if you know the user id
user = User.find(6)
print user.login
print user.credited_name