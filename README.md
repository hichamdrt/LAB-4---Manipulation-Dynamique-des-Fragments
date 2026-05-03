# 📱 LAB 4 — Manipulation Dynamique des Fragments

Application Android développée dans le cadre du cours  
**Programmation Mobile – Android avec Java**

---

## 🧩 Objectif du LAB

Ce laboratoire a pour objectif de comprendre et maîtriser :

- ✅ L'utilisation des **Fragments**
- ✅ La gestion dynamique avec **FragmentManager**
- ✅ Les transactions via **FragmentTransaction**
- ✅ La navigation avec **BackStack**
- ✅ Le remplacement dynamique d’interfaces

---

## 🏗️ Architecture du Projet

L'application contient :

- 🔹 Une `MainActivity`
- 🔹 Deux Fragments :
  - `FragmentOne`
  - `FragmentTwo`
- 🔹 Un `FrameLayout` servant de conteneur dynamique

---

## ⚙️ Fonctionnement

1. L’application démarre avec **FragmentOne**
2. L’utilisateur peut changer de fragment via deux boutons
3. Chaque remplacement est ajouté à la **pile de retour (BackStack)**
4. Le bouton **Back** permet de revenir au fragment précédent

---

## 🧠 Concepts abordés

| Concept | Description |
|----------|------------|
| Fragment | Composant réutilisable d’interface |
| FragmentManager | Gère les fragments dans l’activité |
| FragmentTransaction | Permet d’ajouter, remplacer ou supprimer un fragment |
| BackStack | Permet la navigation arrière |
| setReorderingAllowed | Optimisation des transactions |

---

## 🖥️ Interface Principale

L’activité contient :
<img width="331" height="712" alt="image" src="https://github.com/user-attachments/assets/23b69209-4cf3-4e9f-a47e-de1026fa63d5" />


- Deux boutons horizontaux
- Un `FrameLayout` dynamique

```xml
<FrameLayout
    android:id="@+id/fragment_container"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1" />


