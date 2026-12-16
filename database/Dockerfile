# Image de la base : MariaDB avec les 151 Pokémon déjà dedans.
# Au premier démarrage, MariaDB exécute les fichiers .sql de /docker-entrypoint-initdb.d/.
FROM mariadb:11.4

COPY pokedex.sql /docker-entrypoint-initdb.d/
