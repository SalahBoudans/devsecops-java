# DevSecOps avec Java : pipeline d'intégration continue sécurisée

Atelier pratique du module **Sécurité des applications** (ENSET Mohammedia, Université Hassan II de Casablanca, filières CCN et Master SDIA). Travail individuel de **SALAH EDDINE Boudans**.

Le projet est une petite application **Spring Boot** protégée par **Spring Security**, sur laquelle on met en place un pipeline **GitHub Actions** qui détecte automatiquement les failles de sécurité et empêche la fusion d'un code défectueux.

## Objectifs

- Détecter un défaut de contrôle d'accès (OWASP A01:2021, *Broken Access Control*) grâce à des tests automatisés.
- Détecter une dépendance vulnérable (SCA) et des secrets exposés avec **Trivy**.
- Analyser statiquement le code (SAST) avec **CodeQL**.
- Imposer ces contrôles avant toute fusion dans `main` (*Security Gates*).
- Vérifier qu'une régression de sécurité est bloquée.

## Technologies

Java 21, Spring Boot 3.5.16, Spring Security, Maven, JUnit 5 / MockMvc, GitHub Actions, Trivy, CodeQL.

## Structure du projet

```
.
├── pom.xml
├── .gitignore
├── .github/workflows/
│   ├── devsecops.yml        # jobs ci-tests (JUnit) et security-scan (Trivy)
│   └── codeql.yml           # job analyze (CodeQL, security-extended)
└── src/
    ├── main/java/ma/enset/devsecops/
    │   ├── DevsecopsApplication.java
    │   ├── ApiController.java     # 2 endpoints REST
    │   └── SecurityConfig.java    # règles de contrôle d'accès
    └── test/java/ma/enset/devsecops/
        └── ApiSecurityTest.java   # 4 tests de sécurité (MockMvc)
```

## Politique de sécurité

| Endpoint            | Anonyme | USER | ADMIN |
|---------------------|:-------:|:----:|:-----:|
| `/api/public`       | 200     | 200  | 200   |
| `/api/admin/report` | 401     | 403  | 200   |

La règle clé de `SecurityConfig` est :

```java
.requestMatchers("/api/admin/**").hasRole("ADMIN")
```

La version vulnérable utilisait `.authenticated()` : tout utilisateur connecté accédait à l'administration, et le test `userCannotAccessAdmin` échouait (403 attendu, 200 obtenu).

## Prérequis

- Java 21
- Maven 3.9+
- Git

## Utilisation

```bash
# Compiler, lancer les tests de sécurité et vérifier le build
mvn -B clean verify

# Démarrer l'application (port 8080, authentification HTTP Basic)
mvn spring-boot:run

# Tester les endpoints
curl -i http://localhost:8080/api/public          # 200
curl -i http://localhost:8080/api/admin/report    # 401
```

Résultat attendu de `mvn clean verify` : `Tests run: 4, Failures: 0` et `BUILD SUCCESS`.

## Pipeline GitHub Actions

Chaque `push` et chaque `pull request` déclenchent :

| Workflow / job             | Outil             | Rôle                                                              |
|----------------------------|-------------------|-------------------------------------------------------------------|
| DevSecOps / `ci-tests`     | JUnit + MockMvc   | Exécute `mvn -B clean verify` (tests de contrôle d'accès)         |
| DevSecOps / `security-scan`| Trivy (`fs`)      | Vulnérabilités et secrets, gravités HIGH et CRITICAL, `exit-code: 1` |
| CodeQL / `analyze`         | CodeQL            | Analyse statique Java (`security-extended`)                       |

La branche `main` est protégée : pull request obligatoire, contrôles `ci-tests`, `security-scan` et `analyze` obligatoires, règles appliquées aussi aux administrateurs. Un contrôle rouge bloque la fusion.

## Démarche réalisée

1. **Reproduction du défaut** : 4 tests exécutés, 1 échec (`userCannotAccessAdmin`), `ci-tests` rouge sur GitHub.
2. **Correction** : `authenticated()` remplacé par `hasRole("ADMIN")` sur la branche `fix/admin-access` ; 4 tests réussis.
3. **SCA** : ajout volontaire de `commons-text 1.9` ; Trivy signale **CVE-2022-42889** (CRITICAL, corrigée en 1.10.0) et fait échouer `security-scan` ; la dépendance est ensuite retirée et le scan repasse au vert.
4. **Secrets** : aucun fichier sensible versionné ; `.env` est ignoré par Git.
5. **SAST** : CodeQL exécuté, 0 alerte. Zéro alerte ne prouve pas l'absence de faille : le défaut d'autorisation n'a été détecté que par le test JUnit.
6. **Security Gates** : protection de `main` configurée.
7. **Régression** : la branche `test/security-regression` réintroduit `authenticated()` ; la PR #2 est bloquée (`ci-tests` rouge) puis fermée sans fusion.
8. **Validation finale** : la PR #1 est fusionnée dans `main` une fois les contrôles verts.

## Limites

- Il n'existe pas de règle *Code Scanning* dédiée dans la protection de `main` : le blocage repose sur le statut du job `analyze`, pas sur la sévérité des alertes.
- Les résultats de Trivy dépendent de la base de vulnérabilités au moment de l'exécution.

## Sécurité du dépôt

Aucun secret réel n'est stocké dans ce dépôt. Ne jamais publier de clés API, de jetons ou d'identifiants.

## Auteur

SALAH EDDINE Boudans, ENSET Mohammedia. Le compte rendu technique détaillé (PDF) est remis séparément et n'est pas inclus dans ce dépôt.
