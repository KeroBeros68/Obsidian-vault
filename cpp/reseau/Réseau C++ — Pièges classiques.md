#cpp #reseau #pièges #erreurs #debugging

## 🪤 Piège 1 — Oublier de désactiver la copie

```cpp
class Socket {
    int fd_;
    // pas de = delete sur le constructeur de copie
};

Socket a(AF_INET, SOCK_STREAM, 0);
Socket b = a;   // ❌ compile — copie du fd, double propriétaire
```

```cpp
Socket(const Socket&) = delete;             // ✅
Socket& operator=(const Socket&) = delete;  // ✅
```

Sans suppression explicite, le compilateur génère un constructeur de copie par défaut qui copie `fd_` bêtement — aucune erreur de compilation, juste deux objets qui fermeront le même descripteur à la destruction.

> [!warning] Symptôme typique
> Le programme plante ou ferme la mauvaise connexion bien après l'endroit réel où la copie a eu lieu — le bug se manifeste au moment du second destructeur, pas au moment de la copie.

---

## 🪤 Piège 2 — Lever une exception dans le destructeur

```cpp
~Socket() {
    if (::close(fd_) == -1)
        throw std::system_error(errno, std::generic_category());  // ❌
}
```

Si ce destructeur s'exécute pendant le déroulement de pile d'une exception déjà active, le programme appelle `std::terminate` — immédiatement, sans possibilité de `catch`. Voir [[Réseau C++ 02 — Erreurs réseau, exceptions vs codes d'erreur]].

```cpp
~Socket() {
    ::close(fd_);   // ✅ valeur de retour ignorée volontairement
}
```

---

## 🪤 Piège 3 — Oublier d'invalider la source après un déplacement

```cpp
Socket(Socket&& other) noexcept : fd_(other.fd_) {
    // ❌ other.fd_ pas réinitialisé
}
```

Le destructeur de `other` va fermer le même fd que celui maintenant possédé par le nouvel objet — double `close()` sur le même descripteur.

```cpp
Socket(Socket&& other) noexcept : fd_(other.fd_) {
    other.fd_ = -1;   // ✅ la source ne possède plus rien
}
```

---

## 🪤 Piège 4 — Traiter `recv() == 0` comme une erreur

```cpp
ssize_t n = ::recv(fd_, buf, len, 0);
if (n <= 0)
    throw std::system_error(errno, std::generic_category());   // ❌ confond les deux cas
```

`n == 0` signifie que le pair a fermé la connexion proprement — ce n'est pas une erreur, et `errno` n'a même pas été mis à jour par cet appel (sa valeur est indéfinie dans ce cas précis).

```cpp
if (n == 0) {
    // ✅ connexion fermée par le pair
} else if (n < 0) {
    throw std::system_error(errno, std::generic_category(), "recv");  // ✅ vraie erreur
}
```

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Copie non désactivée | `= delete` sur constructeur et opérateur de copie |
| Exception dans le destructeur | Toujours ignorer/logger, jamais `throw` |
| Source non invalidée après move | `other.fd_ = -1` systématique |
| `recv() == 0` traité comme erreur | Distinguer explicitement de `recv() < 0` |
