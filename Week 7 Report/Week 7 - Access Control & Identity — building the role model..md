
First I need to run the following commands, as the instruction is given to do so:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126192420.png>)

A message returned, which indicates success. In the next step I need to install the tools that I am going to use:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126192658.png>)

Then I check the clock:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126192916.png>)

Now, I need to do similar steps on windows. First I open Windows Powershell (admin), and then run the commands for windows:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126194100.png>)

And now I will complete the tasks below.

### Part A - The role model: who may do what

`Two people, two jobs. Build the roles, put each person in exactly the role they need, and then prove the boundary: the web person can restart the web server and cannot read the password file.` 
I will do this on Linux first, then the same model on Windows.
#### `Linux`

First I check the human accounts and see who holds admin rights:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126195101.png>)

It is obvious who has the admin privileges, but let's run the command that shows exclusively these accounts:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126195439.png>)

And we see, that it is only the `root`.

##### Task A1 - Build two roles and two people.

The company has a web team and a database team. I need to create one role for each. As in this lab, we take groups into account as roles, I first create 2 groups:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126195947.png>)

Now I will create two accounts, and put each in a group. 

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126200425.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126200503.png>)

I assigned the `webadmin` role to `alice` and `dbread` role to bob.

##### Task A2 - Write the least-privilege rule.

The web role must be able to do one thing as root: restart nginx . Not "become root". Not "manage all services".

In order to do that, I will need to write that rule as a file in `/etc/sudoers.d` , then check that the rule files still parse.

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126202610.png>)

##### Task A3 -  Prove the boundary — both halves of it.

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126203206.png>)

As we see, the command I gave a permission to run, ran without any errors, but when trying to run another command, the command did not execute.

#### Task A 4.1 - When does a new role start working? (the experiment)

`This is the part of the lab that surprises nearly everybody, so run it exactly in this order. First, prepare something that only the web role can read — a folder and a file owned by the webadmin group. As root:`

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126203842.png>)

#### Task A 4.2 - Does a granted role reach a session that is already open?

First I need to open a session as `bob` and leave it open:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126204121.png>)

Then in the second window, as the admin, I add `bob` to the `webadmin` role(group):

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126204230.png>)

Now, back in `bob`'s still-open session, I check his group, and try the file again:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126205525.png>)

as I see, the data about the role has not yet been updated. Now I check the same data  as the admin:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126205541.png>)

It has been updated in general, but for the `group`, to take the changes into account, I must restart the session as bob:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126205651.png>)

Now, as we can see the changes got updated here as well.

#### Task A5 - The other model, from Week 2.

Now as `bob`, I need create a file in his home folder that only he can read, and then show that `alice` cannot read it — even though alice has a sudo rule and `bob` has none.

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126210035.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126210155.png>)

It behaves like this, as the home folder for `bob`, defined by current settings, is intended for `bob` only.
#### Task A6 - Same model on Windows.

I add the users:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126210357.png>)

Then I add the groups(roles):

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126210440.png>)

Now I assign the roles to the users:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126210544.png>)

Now I check the groups and the users assigned to them:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126210628.png>)

### Part B - Password policy and a second factor.

#### Task B1 - Set the quality rules, then break them on purpose.

The system must require at least 12 characters, one digit and one capital letter. 

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126211912.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126211830.png>)

Now I check the rule. As I did not add any password for `alice` and `bob`, I will add them as root, and then check the password rule. I will disable the rule, add password `alice123` and `bob123` for the users, and enable the rule again, to check.

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126212544.png>)

Firstly I typed `al123ice`, secondly I typed `al123`, and then `alicealice123`. And the outputs indicate that the rules worked correctly.

Now I will add, several more rules:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126212843.png>)

This means, the password must contain at least 12 characters, have at least one digit and at least one capital letter. Now I will update `alice`'s password to `AliceAlice123`.

#### Task B2 - Set the aging rules.

For `alice` I need to set the following password aging rules: a password may live at most 90 days, may not be changed twice within 1 day, and she gets 7 days of warning:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126213127.png>)

Now if I try to change `alice`'s password again, I will get the following output:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126213358.png>)

Which indicates that the rule works correctly.

#### Task B3 - Add the second factor to the SSH login.

*Make `alice`'s SSH login require her password and a six-digit code. Enrol her, add the check to the login list, switch on all three SSH settings from the table (the last one, AuthenticationMethods keyboardinteractive , is what actually forces the code — skip it and you log in with the password alone), prove the settings are in effect, test the config with sudo sshd -t , restart the server, and then log in as alice over SSH and record what you are asked.*

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261126214114.png>)

I will copy the secret key in a text file, as I will need it later. As the command uses `alice`'s home directory, I confirm that the folder exists:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127192758.png>)

With the next step, I add the code check:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127193058.png>)

As the order of the log in depends where I add the google authenticator check, I will add it so that authentication is required, after writing the password:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127193204.png>)

Now, I modify the SSH server's settings:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127195623.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127195752.png>)

The previous value was `no`, next:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127195833.png>)

This one already has the value needed, next:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127200701.png>)

And as by default there is no such value, I added this to the end of the file. Then I save the file, exit, and check if there are any errors in the `sshd` config file:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127201235.png>)

As it did not give any answer, means the config is properly done. One last check, that the settings are in effect:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127201845.png>)

Now, I restart the SSH, so the changes of config are read, as it reads the config at the start of it's work:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127202736.png>)

And then, I log in over SSH on my own machine, but before that I add the QR code to google authenticator app on my phone:

<img src="Week7/photo_2026-11-27_20-40-55.jpg" alt="PowerShell Get-LocalUser output" width="300">

And now, I log in:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127203216.png>)

And everything worked out fine. Now let's try correct password, but wrong code:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127203952.png>)

It does not mention, why the connection closed, or anything so, and it is quiet a good feature from the point of view of security.

#### Task B4 - The same policy on Windows — and find what is missing.

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127212347.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127212532.png>)

And as we can see, the changes have been made successfully:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127213119.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127213139.png>)

Now, let's check how the password enforcement works, first I type `alice11` as the new password:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127214038.png>)

Now, I type 13 character long password, which is `alicealice123`:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127214251.png>)

The only difference between Windows and Linux configurations, is that Windows does not enforce to have any capital letters or numbers in the password:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127220322.png>)

now I will try three different passwords to see if the config works: `alicealicealice`, `alicealice112` and `AliceAlice123`, and one so it passes the filters, which will be `AliceAlice123##`:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127221122.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127221145.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127221205.png>)

And now the last attempt(`BobBobBobBob123##`):

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127221836.png>)

And it worked. I did not write anything related to the word `alice`, as it violates the `No username match` rule.

#### Task C - Clear everything

Now, I will remove the roles(groups) and the accounts on both systems, and also the account, that the adversary left behind, in the week 6, on ubuntu-lab:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127224633.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127224659.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127230025.png>)

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127230233.png>)

Because `Remove-LocalUser` doesn't delete the profile folder, `C:\Users\alice` and `C:\Users\bob` stay behind. To remove the profiles cleanly:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127230631.png>)

Now, I do the check:

![PowerShell Get-LocalUser output](<Week7/Pasted image 20261127231933.png>)

And all done.