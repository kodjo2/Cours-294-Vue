<template>
  <div class="container">
    <h1>Apprendre les formulaires avec Vue.js</h1>
    <p>Bienvenue dans ce tutoriel consacré aux formulaires.</p>

    <form @submit.prevent="envoyerFormulaire">
      <div class="form-group">
        <label>Prénom</label>
        <input
          type="text"
          v-model="prenom"
          placeholder="Votre prénom"
          required
        />
      </div>

      <div class="form-group">
        <label>Nom</label>
        <input type="text" v-model="nom" placeholder="Votre nom" required />
      </div>

      <div class="form-group">
        <label>Adresse email</label>
        <input type="email" v-model="email" placeholder="exemple@email.com" />
      </div>

      <div class="form-group">
        <label>Mot de passe</label>
        <input
          type="password"
          v-model="motDePasse"
          placeholder="Votre mot de passe"
        />
      </div>

      <div class="form-group">
        <label>Votre pays</label>
        <select v-model="pays">
          <option value="">Choisissez un pays</option>
          <option value="Suisse">Suisse</option>
          <option value="France">France</option>
          <option value="Belgique">Belgique</option>
          <option value="Canada">Canada</option>
        </select>
      </div>

      <div class="form-group">
        <label>Genre</label>
        <label>
          <input type="radio" value="Homme" v-model="genre" />
          Homme
        </label>
        <label>
          <input type="radio" value="Femme" v-model="genre" />
          Femme
        </label>
        <label>
          <input type="radio" value="Autre" v-model="genre" />
          Autre
        </label>
      </div>

      <div class="form-group">
        <label>Vos loisirs</label>
        <label>
          <input type="checkbox" value="Sport" v-model="loisirs" />
          Sport
        </label>
        <label>
          <input type="checkbox" value="Musique" v-model="loisirs" />
          Musique
        </label>
        <label>
          <input type="checkbox" value="Lecture" v-model="loisirs" />
          Lecture
        </label>
      </div>
      <div class="form-group">
        <label>Votre message</label>
        <textarea
          v-model="message"
          placeholder="Écrivez votre message..."
          rows="4"
        ></textarea>
      </div>

      <button type="submit">Envoyer</button>

      <div class="result">
        <h3>Résultat</h3>
        <p>Prénom : {{ prenom }}</p>
        <p>Nom : {{ nom }}</p>
      </div>
      <p v-if="erreur" class="error">
        {{ erreur }}
      </p>
    </form>
    <div v-if="formulaireEnvoye" class="result">
      <h2>Récapitulatif</h2>
      <p>Prénom : {{ prenom }}</p>
      <p>Nom : {{ nom }}</p>
      <p>Email : {{ email }}</p>
      <p>Pays : {{ pays }}</p>
      <p>Genre : {{ genre }}</p>
      <p>Loisirs : {{ loisirs.join(", ") }}</p>
      <p>Message : {{ message }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      prenom: "",
      nom: "",
      email: "",
      motDePasse: "",
      pays: "",
      genre: "",
      loisirs: [],
      message: "",
      erreur: "",
      formulaireEnvoye: false,
    };
  },
  methods: {
    envoyerFormulaire() {
      if (this.prenom.length < 2) {
        this.erreur = "Le prénom doit contenir au moins 2 caractères.";
        return;
      }
      this.erreur = "";
      this.formulaireEnvoye = true;
    },
  },
};
</script>
