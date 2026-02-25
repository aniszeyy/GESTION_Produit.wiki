
<!-- Description pour le repository GitHub - À copier dans la section "About" ou README -->
<div align="center">
  <h1>🛒 GESTION PRODUITS</h1>
  <p>Application Windows Forms C# pour la gestion de stock et de produits</p>
  
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
</div>

<hr>

<h2>📋 Description</h2>
<p>
  <strong>GESTION PRODUITS</strong> est une application de bureau développée en <strong>C# Windows Forms</strong> 
  permettant de gérer un catalogue de produits avec leurs catégories. 
  L'application utilise <strong>ADO.NET</strong> pour communiquer avec une base de données <strong>SQL Server LocalDB</strong>.
</p>

<h3>✨ Fonctionnalités principales</h3>
<ul>
  <li>📝 <strong>CRUD complet</strong> : Créer, Lire, Modifier, Supprimer des produits</li>
  <li>🏷️ <strong>Gestion des catégories</strong> : Liaison produit-catégorie</li>
  <li>📊 <strong>Affichage DataGridView</strong> : Visualisation tabulaire des données</li>
  <li>💾 <strong>Mode déconnecté</strong> : Utilisation de DataSet + SqlDataAdapter</li>
  <li>🔍 <strong>Validation</strong> : Vérification des champs et gestion des erreurs</li>
</ul>

<h2>🛠️ Stack Technique</h2>
<table>
  <tr>
    <td><strong>Langage</strong></td>
    <td>C# 9.0 / .NET 6.0+</td>
  </tr>
  <tr>
    <td><strong>UI</strong></td>
    <td>Windows Forms</td>
  </tr>
  <tr>
    <td><strong>Database</strong></td>
    <td>SQL Server Express LocalDB</td>
  </tr>
  <tr>
    <td><strong>Data Access</strong></td>
    <td>ADO.NET (SqlConnection, SqlDataAdapter, DataSet)</td>
  </tr>
  <tr>
    <td><strong>Pattern</strong></td>
    <td>Architecture déconnectée</td>
  </tr>
</table>

<h2>🚀 Démarrage rapide</h2>

<h3>Prérequis</h3>
<ul>
  <li>Windows 10/11</li>
  <li><a href="https://dotnet.microsoft.com/download">.NET 6.0 SDK</a></li>
  <li><a href="https://docs.microsoft.com/fr-fr/sql/database-engine/configure-windows/sql-server-express-localdb">SQL Server LocalDB</a></li>
</ul>

<h3>Installation</h3>
<pre>
git clone https://github.com/aniszeyy/GESTION_Produit.git
cd GESTION_Produit
dotnet build
dotnet run
</pre>

<h2>📸 Capture d'écran</h2>
<p>
  <em>Interface principale avec formulaire de saisie et grille de données</em>
</p>

<h2>🗄️ Schéma de la base de données</h2>
<pre>
┌─────────────────┐       ┌──────────────────┐
│   Categorie     │       │     Produit      │
├─────────────────┤       ├──────────────────┤
│ PK idCategorie  │◄──────┤ FK idCategorie   │
│    nom          │       │ PK reference     │
└─────────────────┘       │    designation   │
                          │    quantite      │
                          └──────────────────┘
</pre>

<hr>

<div align="center">
  <p>👨‍💻 Développé par <strong>aniszeyy</strong></p>
  <p>⭐ Star ce repo si tu l'utilises !</p>
</div>