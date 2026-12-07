# Getting Started: your first book in 5 minutes

You need the toolkit installed first. See [[Install and Update]] if you have not done that yet.

## 1. Open the toolkit

Double-click **SeriousBooks Toolkit** on your Desktop or in the Start menu. It opens in your web browser at a local address. Only your own computer can see it.

## 2. Follow the New book wizard

The first time, with no book yet, a five-step **New book** wizard starts. You can open it again later with the **New book** button on the [[Library]] or [[Projects]] page.

![The first step of the New book wizard](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/wizard.png)

1. **Book basics.** A title is enough to start. The author name is filled in from your master folder if you set one.
2. **Chapters.** Pick a folder or files. The toolkit **copies** them; your originals are not moved or changed. Markdown (`.md`), plain text (`.txt`) and Word (`.docx`) all work. Coming from Google Docs or Scrivener? Use **Google Docs export** or **Scrivener project** on this step (see below).
3. **Front and back.** Optional pages such as a dedication or about-the-author note. See [[Front and Back Matter]].
4. **Cover.** Optional. You can add one later on the [[Cover]] page.
5. **Review and build.** Creates the book folder, runs a first build and check, and opens the [[Dashboard]].

## 3. Look at the result

- On the [[Dashboard]] you see word counts, the last build and any warnings.
- Open [[Preview]] to read the EPUB in a Kindle-style frame.
- Find the finished EPUB in the book's `output` folder. The **Files the toolkit made** list on the Dashboard links to it.

## 4. If you already have a book folder

A book is a folder with a `book.yaml` file and a `chapters` folder inside. On the wizard's first step click **I already have a book folder**, or go to [[Projects]] and use **Add project**.

## Coming from Google Docs or Scrivener

- **Google Docs:** give each chapter title the **Heading 1** style, then **File > Download > Microsoft Word (.docx)**. In the wizard pick **Google Docs export**.
- **Scrivener (2 or 3):** close Scrivener first, then pick **Scrivener project** and choose the `.scriv` project.

The importer only reads your file. It writes numbered Markdown chapters and never overwrites existing ones.

## Where things are kept

On Windows the usual place is `C:\Users\YourName\seriousbooks`. Each book is its own folder there. The `_master` folder holds author details you reuse for every book (see [[Master Settings]]).

Next: [[Dashboard]], [[Chapters]], [[Build & tools]].
