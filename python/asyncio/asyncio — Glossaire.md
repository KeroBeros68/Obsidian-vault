#python #asyncio #glossaire #référence

| Terme | Définition |
|---|---|
| **@asynccontextmanager** | Décorateur pour créer un async context manager depuis un générateur |
| **ASGI** | Async Server Gateway Interface — protocole de FastAPI, Starlette |
| **async for** | Itération sur un async iterable |
| **async with** | Context manager asynchrone — `__aenter__` / `__aexit__` |
| **asyncio.as_completed()** | Itère sur les tasks dans l'ordre de completion |
| **asyncio.create_task()** | Planifie une coroutine comme Task concurrente immédiatement |
| **asyncio.Event** | Signal one-shot — `set()` réveille tous les `wait()` |
| **asyncio.gather()** | Lance N awaitables en parallèle, retourne les résultats dans l'ordre d'entrée |
| **asyncio.Lock** | Mutex — exclusion mutuelle entre coroutines |
| **asyncio.Queue** | File thread-safe pour la communication entre coroutines |
| **asyncio.run()** | Crée une event loop, exécute une coroutine, ferme proprement |
| **asyncio.Semaphore** | Limite le nombre de coroutines accédant simultanément à une ressource |
| **asyncio.shield()** | Protège une coroutine de l'annulation |
| **asyncio.sleep()** | Suspend la coroutine pendant N secondes — rend la main à la loop |
| **asyncio.TaskGroup** | Gestionnaire de contexte pour un groupe de tasks (Python 3.11+) |
| **asyncio.timeout()** | Context manager de timeout (Python 3.11+) |
| **asyncio.to_thread()** | Exécute une fonction bloquante dans un thread (Python 3.9+) |
| **asyncio.wait()** | Attend N tasks avec contrôle fin (FIRST_COMPLETED, timeout…) |
| **asyncio.wait_for()** | Timeout sur une coroutine avec annulation automatique (3.7+) |
| **await** | Suspend la coroutine courante et rend la main à l'event loop |
| **Awaitable** | Objet qu'on peut `await` — coroutine, Task, ou Future |
| **backpressure** | Mécanisme limitant la production quand la consommation est trop lente |
| **CancelledError** | Exception levée dans une coroutine annulée — toujours re-raise |
| **circuit breaker** | Pattern qui coupe les appels en cas de défaillances répétées |
| **coroutine** | Fonction définie avec `async def` — suspendue à chaque `await` |
| **CPU-bound** | Tâche limitée par le calcul — nécessite multiprocessing ou threads |
| **debounce** | N'exécuter une fonction qu'après un délai sans nouvel appel |
| **event loop** | Boucle centrale qui ordonnance et exécute les coroutines et callbacks |
| **ExceptionGroup** | Groupe d'exceptions (Python 3.11+) — levé par TaskGroup |
| **fan-out / fan-in** | Distribuer N tâches (fan-out) puis rassembler les résultats (fan-in) |
| **Future** | Résultat futur positionné manuellement — primitive bas niveau |
| **I/O-bound** | Tâche limitée par les entrées/sorties — idéale pour asyncio |
| **run_in_executor()** | Exécute une fonction dans un thread ou process pool |
| **sentinel** | Objet unique signalant la fin d'une queue (`None` ou objet spécial) |
| **Task** | Wrapper autour d'une coroutine planifiée sur l'event loop |
| **throttle** | Limiter la fréquence d'exécution d'une fonction |
