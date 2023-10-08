If you want to use Google Colab (https://colab.research.google.com/), it would be nice if you could clone the repo directly. There are a number of ways to do this.

## Using local sync

Google colab has access to your Google Drive, so one obvious option is to sync a drive to your local machine and clone the repository into drive on your local machine. The local machine will then sync with Google Drive and you can access the files from there.

This can get a little clunky and you have to make sure that the files sync properly.

## Use `!` `%` operators to clone directly in Colab cells

Sauce: https://medium.com/@ashwindesilva/how-to-use-google-colaboratory-to-clone-a-github-repository-e07cf8d3d22b

First mount the drive
```
from google.colab import drive
drive.mount('/content/gdrive')
```
Note you'll get a pop up and you'll need to grant permissions.

The default folder Colab starts in is `gdrive/MyDrive/Colab Notebooks`. You can see what's inside there by using
```
! ls 'gdrive/MyDrive/Colab Notebooks'
```

It would make sense to clone your repository into here (but you can do it somewhere else too) if you wanted.

```
%cd 'gdrive/MyDrive/Colab Notebooks'
! git clone https://github.com/edubergeek/dscovrmatic.git
```

Now you should have the files.

Recommended you have a auxiliary notebook to handle these git procedures as you'll likely need to include some credentials..

## Additional git operations

First you'll need to get into the repository. e.g.

```
%cd 'gdrive/MyDrive/Colab Notebooks/dscovrmatic'
```

Then you should be able to `! git pull` or `! git commit -a` or `! git push ...`

### Configuration

You might get an error the first time you try to commit.

```
Run

  git config --global user.email "[you@example.com](mailto:you@example.com)"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository
```
https://stackoverflow.com/questions/59454990/how-to-push-from-colab-to-github