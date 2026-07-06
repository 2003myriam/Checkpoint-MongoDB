# MongoDB CRUD Checkpoint

## 📌 Description

Ce projet a été réalisé dans le cadre du **MongoDB Checkpoint**. L'objectif est de manipuler les opérations CRUD (Create, Read, Update, Delete) en utilisant MongoDB Shell (`mongosh`).

---

## 🎯 Objectifs

- Créer une base de données.
- Créer une collection.
- Insérer plusieurs documents.
- Effectuer des opérations de lecture (Read).
- Mettre à jour un document (Update).
- Supprimer des documents (Delete).

---

## 🗄️ Base de données

**Nom de la base de données :**

```text
contact
```

**Collection :**

```text
contactlist
```

---

## 📥 Données insérées

Les documents suivants ont été ajoutés dans la collection :

| Last Name | First Name | Email | Age |
|------------|------------|----------------|-----|
| Ben | Moris | ben@gmail.com | 26 |
| Kefi | Seif | kefi@gmail.com | 15 |
| Emilie | brouge | emilie.b@gmail.com | 40 |
| Alex | brown | — | 4 |
| Denzel | Washington | — | 3 |

---

## ✅ Opérations réalisées

### 1. Create

Création de la base de données et de la collection.

Insertion des documents avec :

```javascript
db.contactlist.insertMany([...])
```

---

### 2. Read

Les opérations suivantes ont été effectuées :

- Afficher tous les contacts.
- Afficher un contact à partir de son `_id`.
- Afficher les contacts ayant un âge supérieur à 18 ans.
- Rechercher les contacts dont le nom contient une chaîne de caractères avec `$regex`.

Exemples :

```javascript
db.contactlist.find()

db.contactlist.find({
  age: { $gt: 18 }
})

db.contactlist.find({
  lastName: { $regex: "ah" }
})
```

---

### 3. Update

Modification du prénom du contact :

**Avant**

```
Kefi Seif
```

**Après**

```
Kefi Anis
```

Commande utilisée :

```javascript
db.contactlist.updateOne(
  {
    lastName: "Kefi",
    firstName: "Seif"
  },
  {
    $set: {
      firstName: "Anis"
    }
  }
)
```

---

### 4. Delete

Suppression des contacts ayant un âge inférieur à 5 ans.

Commande utilisée :

```javascript
db.contactlist.deleteMany({
  age: { $lt: 5 }
})
```

Les contacts supprimés sont :

- Alex
- Denzel

---

## 📚 Concepts MongoDB utilisés

- `use`
- `createCollection()`
- `insertMany()`
- `find()`
- `findOne()`
- `updateOne()`
- `deleteMany()`

### Opérateurs

- `$gt` → Greater Than (>)
- `$lt` → Less Than (<)
- `$set` → Modifier un champ
- `$regex` → Recherche par expression régulière

---
 