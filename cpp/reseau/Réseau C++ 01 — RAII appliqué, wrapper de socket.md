#cpp #reseau #raii

## Un socket est une ressource comme une autre

Un descripteur de socket (`int fd` côté C — voir [[Sockets 01 — Modèle client-serveur & types de sockets]]) s'acquiert avec `::socket()` et se libère avec `::close()`. Exactement le même schéma acquisition/libération qu'un `new`/`delete` ou un `fopen`/`fclose` : c'est donc un candidat direct pour le RAII déjà vu en C++ (voir [[Mémoire moderne C++ 01 — RAII]]).

```cpp
class Socket {
public:
    explicit Socket(int domain, int type, int protocol)
        : fd_(::socket(domain, type, protocol))
    {
        if (fd_ == -1)
            throw std::system_error(errno, std::generic_category(), "socket");
    }

    ~Socket() {
        if (fd_ != -1)
            ::close(fd_);   // jamais de throw ici — voir fiche 02
    }

    int get() const noexcept { return fd_; }

private:
    int fd_;
};
```

Le destructeur ferme systématiquement le socket, même si une exception traverse la pile plus haut — c'est tout l'intérêt du RAII par rapport à un `close()` manuel que l'on peut oublier sur un chemin d'erreur.

## Pas de copie — un fd ne se duplique pas implicitement

Copier un `Socket` copierait son `int fd_`, donnant deux objets qui croient chacun posséder — et donc fermer — le même descripteur. Le second `close()` échouerait silencieusement (ou pire, fermerait un fd réutilisé entre-temps par le système pour autre chose).

```cpp
class Socket {
    // ...
    Socket(const Socket&) = delete;
    Socket& operator=(const Socket&) = delete;
};
```

> [!warning] `close()` sur un fd déjà fermé
> Si un fd est fermé deux fois, le second appel échoue avec `EBADF` — ou pire, ferme un fd légitime qu'un autre thread venait d'ouvrir et auquel le système a réattribué le même numéro entre-temps. Désactiver la copie supprime ce risque à la racine plutôt que de le gérer au cas par cas.

## Move-only : transférer la propriété, pas la dupliquer

Un `Socket` reste déplaçable : la propriété du fd passe d'un objet à l'autre, et la source est invalidée pour que son destructeur ne ferme rien.

```cpp
Socket(Socket&& other) noexcept : fd_(other.fd_) {
    other.fd_ = -1;   // la source ne possède plus rien
}

Socket& operator=(Socket&& other) noexcept {
    if (this != &other) {
        if (fd_ != -1) ::close(fd_);
        fd_ = other.fd_;
        other.fd_ = -1;
    }
    return *this;
}
```

Ce schéma est identique à celui de `std::unique_ptr` (voir [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]]) : `fd_` joue le rôle du pointeur brut possédé, `-1` joue le rôle de `nullptr`.

> [!tip] `Socket` ressemble à un `unique_ptr<int, décliné pour les fd>`
> Même logique de propriété unique, même schéma move-only. La bibliothèque standard ne fournit pas de wrapper générique pour les descripteurs système (contrairement aux pointeurs) — c'est à l'appelant de l'écrire, comme ici.

## Prérequis & suite

- [[Réseau C++ — Index des fiches]] ← retour à l'index du module
- [[Réseau C++ 02 — Erreurs réseau, exceptions vs codes d'erreur]] ← suite logique
- [[Mémoire moderne C++ 01 — RAII]] ← prérequis (principe RAII)
- [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]] ← prérequis (move semantics)
- [[Sockets 01 — Modèle client-serveur & types de sockets]] ← prérequis (API socket() en C)
