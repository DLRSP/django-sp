socialprofile 1.24.18 (2027-01-01)
==================================

No significant changes.


socialprofile 1.24.17 (2026-12-31)
==================================

No significant changes.


socialprofile 1.24.16 (2026-12-25)
==================================

No significant changes.


socialprofile 1.24.15 (2026-12-20)
==================================

No significant changes.


socialprofile 1.24.14 (2026-12-17)
==================================

No significant changes.


socialprofile 1.24.13 (2026-12-16)
==================================

No significant changes.


socialprofile 1.24.12 (2026-12-16)
==================================

No significant changes.


socialprofile 1.24.11 (2026-12-11)
==================================

No significant changes.


socialprofile 1.24.10 (2026-12-06)
==================================

No significant changes.


socialprofile 1.24.9 (2026-12-05)
=================================

No significant changes.


socialprofile 1.24.8 (2026-12-04)
=================================

No significant changes.


socialprofile 1.24.7 (2026-12-03)
=================================

No significant changes.


socialprofile 1.24.6 (2026-12-02)
=================================

No significant changes.


socialprofile 1.24.5 (2026-11-30)
=================================

No significant changes.


socialprofile 1.24.3 (2026-10-31)
=================================

No significant changes.


socialprofile 1.23.61 (2026-10-28)
==================================

No significant changes.


socialprofile 1.23.60 (2026-10-27)
==================================

No significant changes.


socialprofile 1.23.59 (2026-10-25)
==================================

No significant changes.


socialprofile 1.23.58 (2026-10-24)
==================================

No significant changes.


socialprofile 1.23.57 (2026-10-22)
==================================

No significant changes.


socialprofile 1.23.56 (2026-10-21)
==================================

No significant changes.


socialprofile 1.23.55 (2026-10-20)
==================================

No significant changes.


socialprofile 1.23.54 (2026-10-17)
==================================

No significant changes.


socialprofile 1.23.53 (2026-10-14)
==================================

No significant changes.


socialprofile 1.23.52 (2026-10-12)
==================================

No significant changes.


socialprofile 1.23.51 (2026-10-11)
==================================

No significant changes.


socialprofile 1.23.50 (2026-10-10)
==================================

No significant changes.


socialprofile 1.23.49 (2026-10-09)
==================================

No significant changes.


socialprofile 1.23.48 (2026-10-08)
==================================

No significant changes.


socialprofile 1.23.47 (2026-10-07)
==================================

No significant changes.


socialprofile 1.23.46 (2026-10-06)
==================================

No significant changes.


socialprofile 1.23.45 (2026-10-05)
==================================

No significant changes.


socialprofile 1.23.44 (2026-09-29)
==================================

No significant changes.


socialprofile 1.23.43 (2026-09-28)
==================================

No significant changes.


socialprofile 1.23.42 (2026-09-26)
==================================

No significant changes.


socialprofile 1.23.41 (2026-09-24)
==================================

No significant changes.


socialprofile 1.23.40 (2026-09-22)
==================================

No significant changes.


socialprofile 1.23.39 (2026-09-19)
==================================

No significant changes.


socialprofile 1.23.38 (2026-09-18)
==================================

No significant changes.


socialprofile 1.23.37 (2026-09-16)
==================================

Bug Fixes
---------

- Drop ``{% include … only %}`` on select (Python 3.14 ``BaseContext.__copy__``)
  and coerce ``SESSION_COOKIE_SAMESITE`` to ``Lax`` in ``apply_sp_defaults`` so
  OAuth complete keeps the session cookie after IdP redirect.
- Fix social login for ``social-auth-app-django`` 6.0+ by rendering CSRF-protected POST
  forms for ``social:begin`` (and POST disconnect links). Add
  ``socialprofile.conf.apply_sp_defaults`` for production HTTPS OAuth redirect settings.


socialprofile 1.23.36 (2026-09-15)
==================================

- Drop optional ``htmlmin`` middleware from test settings so CI Client tests
  for POST social:begin run without an undeclared dependency.


socialprofile 1.23.35 (2026-09-15)
==================================

- Fix social login for ``social-auth-app-django`` 6.0.0+: provider buttons use
  CSRF-protected POST forms instead of GET links (HTTP 405 in production).
- Add ``socialprofile.conf.apply_sp_defaults`` to centralise redirect URLs,
  pipeline defaults, Axes proxy settings, and ``SOCIAL_AUTH_REDIRECT_IS_HTTPS``
  behind nginx/gunicorn.
- Sanitize ``next`` on the select page; correct private-profile visibility check.


socialprofile 1.23.34 (2026-09-12)
==================================

No significant changes.


socialprofile 1.23.33 (2026-09-11)
==================================

No significant changes.


socialprofile 1.23.32 (2026-09-10)
==================================

No significant changes.


socialprofile 1.23.31 (2026-09-08)
==================================

No significant changes.


socialprofile 1.23.30 (2026-09-07)
==================================

No significant changes.


socialprofile 1.23.29 (2026-09-04)
==================================

No significant changes.


socialprofile 1.23.28 (2026-09-03)
==================================

No significant changes.


socialprofile 1.23.27 (2026-09-01)
==================================

No significant changes.


socialprofile 1.23.26 (2026-08-28)
==================================

No significant changes.


socialprofile 1.23.25 (2026-08-27)
==================================

No significant changes.


socialprofile 1.23.24 (2026-08-26)
==================================

No significant changes.


socialprofile 1.23.23 (2026-08-21)
==================================

No significant changes.


socialprofile 1.23.22 (2026-08-18)
==================================

No significant changes.


socialprofile 1.23.21 (2026-08-15)
==================================

No significant changes.


socialprofile 1.23.20 (2026-08-14)
==================================

No significant changes.


socialprofile 1.23.19 (2026-08-13)
==================================

No significant changes.


socialprofile 1.23.18 (2026-08-12)
==================================

No significant changes.


socialprofile 1.23.17 (2026-08-10)
==================================

No significant changes.


socialprofile 1.23.16 (2026-08-09)
==================================

No significant changes.


socialprofile 1.23.15 (2026-07-17)
==================================

No significant changes.


socialprofile 1.23.14 (2026-07-15)
==================================

No significant changes.


socialprofile 1.23.13 (2026-07-14)
==================================

No significant changes.


socialprofile 1.23.12 (2026-07-10)
==================================

No significant changes.


socialprofile 1.23.11 (2026-07-09)
==================================

No significant changes.


socialprofile 1.23.10 (2026-07-08)
==================================

No significant changes.


socialprofile 1.23.9 (2026-07-07)
=================================

No significant changes.


socialprofile 1.23.8 (2026-07-03)
=================================

No significant changes.


socialprofile 1.23.7 (2026-07-02)
=================================

Bug Fixes
---------

- Make the profile homepage URL field assume the ``https`` scheme on Django 5.x,
  matching the default that Django 6.0 adopts, so the form no longer raises a
  deprecation warning while staying compatible with Django 4.2.


Improved Documentation
----------------------

- Document the recommended ``SOCIAL_AUTH_ACTIVE_USERS_FILTER`` setting so social
  login restricts account lookups to active users consistently across the
  supported ``social-auth-app-django`` releases.


socialprofile 1.23.6 (2026-06-27)
=================================

No significant changes.


socialprofile 1.23.5 (2026-06-27)
=================================

No significant changes.


socialprofile 1.23.4 (2026-06-23)
=================================

No significant changes.


Django_Errors 0.9.4-dev (2021-11-12)
====================================


No significant changes.
