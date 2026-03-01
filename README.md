const express = require("express");
const passport = require("passport");
const GoogleStrategy = require("passport-google-oauth20").Strategy;
const session = require("express-session");

const app = express();

// Configuração da sessão
app.use(session({ secret: "segredo", resave: false, saveUninitialized: true }));

// Inicializa o Passport
app.use(passport.initialize());
app.use(passport.session());

// Configuração da estratégia Google
passport.use(new GoogleStrategy({
    clientID: "SEU_CLIENT_ID",
    clientSecret: "SEU_CLIENT_SECRET",
    callbackURL: "/auth/google/callback"
}, (accessToken, refreshToken, profile, done) => {
    // Aqui você pode salvar os dados do usuário em um local isolado
    return done(null, profile);
}));

passport.serializeUser((user, done) => done(null, user));
passport.deserializeUser((obj, done) => done(null, obj));

// Rota de login
app.get("/auth/google", passport.authenticate("google", { scope: ["profile", "email"] }));

// Callback do Google
app.get("/auth/google/callback",
    passport.authenticate("google", { failureRedirect: "/" }),
    (req, res) => {
        res.send("Login realizado com sucesso!");
    }
);

app.listen(3000, () => console.log("Servidor rodando na porta 3000"));
