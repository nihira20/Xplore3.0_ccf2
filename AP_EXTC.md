#  How to Create a Pull Request.


## 1. Fork the Repository

1. Go to the repo/folder on GitHub you want to contribute to.
2. Click the Fork button.
3. This creates your own copy of the repository on github.

Now you have your own version of the project on github.

---

## 2. Clone Your Fork

Copy the repository to your computer(local):

```
git clone https://github.com/your-username/repository-name.git
```

Go inside the folder:

```
cd repository-name
```

---

## 3. Create a New Branch

create a different branch for the sake of not messing up main branch

```
git checkout -b my-new-feature
```

Now you are working safely in your own branch.

---

## 4. Make Changes

Edit the files you want to change.

Save the files.

---

## 5. Add and Commit Changes

After editing files, you must stage and commit your changes.

Stage all changes:

```bash
git add .

Or stage a specific file:

git add filename.ext
Commit the staged changes:

git commit -m "Add meaningful message describing the changes"

Always write clear and descriptive commit messages.


---

This is short, professional, and perfect for your repo ✅

## 6. Push the Branch to GitHub

push it offfff

```
git push origin my-new-feature
```

---

## 7. Create the Pull Request

1. Go to your fork on GitHub.
2. You will see a button: **Compare & pull request**.
3. Click it.
4. Add a clear title and description.
5. Click **Create Pull Request**.

Your Pull Request is now submitted.

---
