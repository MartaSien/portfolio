## Dashboard for Hackerspace Trójmiasto inventory database.

### Introduction

Script that generates a summary of Hackerspace Trójmiasto inventory database, in a form of a static website.

### Hackerspace Trójmiasto inventory database

[Hackerspace Trójmiasto](https://hs3.pl/) (abbrv. HS3) is a community focused on technology, as well as a physical space for creating projects and events. To share the information about available tools, projects and other resources to all users, we looked for a simple and low cost inventory management solution. In the end, I've proposed to use our selfhosted [Discourse forum](https://kb.hs3.pl/c/hs3/baza-wiedzy-hackerspaceu/9), and designed a simple process around it. Thanks to help from many other hackerspace members, it's been a success. Currently, we have 460 records in our database and I've heard from many people that it made it much easier to find tools.

What I love about this solution:

- we have the Discourse's ecosystem of plugins
- it's completely open source
- the database is completely public
- creating new records is as easy and accessible as making new posts
- it helped us engage new users to Discourse, as we've been trying to be less reliant on commercial solutions, such as Discord or GitHub

We've also settled for a simple and low cost way to mark resources in the physical space. Each one has a sticker with a QR code that leads to the Discourse record. The posts are generated with a unique ID, available in the URL. At first, we toyed with the idea to generate a unique UUID or mnemonic. It was fun to explore these algorithms, but there is nothing like finding a reliable tool that can solve it for you. 🙂

At HS3, we have a [label printer](https://kb.hs3.pl/t/drukarka-brother-pt-e550wsp/139) and I've designed a template for an inventory record sticker. This makes the whole process of adding a new record and marking it in a physical space fast, simple and as easy to maintain as possible, without using more expensive solutions like [RFID](https://pl.wikipedia.org/wiki/RFID).

<img class="img-fluid" src="static/db-lego.jpeg" alt="Sample database record - LEGO"/>
