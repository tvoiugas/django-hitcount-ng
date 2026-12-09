django-hitcount-ng
==================

.. image:: https://github.com/tvoiugas/django-hitcount-ng/actions/workflows/ci.yml/badge.svg
    :target: https://github.com/tvoiugas/django-hitcount-ng/actions/workflows/ci.yml

Maintained fork of `django-hitcount <https://github.com/thornomad/django-hitcount>`_
(no release since 1.3.5, January 2022), revived for Django 5.2–6.1 and Python 3.10–3.14.

What's new in 2.0.0
-------------------
- UUID and string primary keys (backward-compatible migration)
- CSP nonce support for Django 6; no jQuery required
- 8 long-standing bugs fixed, including X-Forwarded-For IP parsing
- 95 tests, 99% coverage; CI across the Django/Python matrix, SQLite and PostgreSQL

Install
-------
Not on PyPI yet. Install from GitHub:

.. code-block:: bash

    pip install git+https://github.com/tvoiugas/django-hitcount-ng.git

Quick start
-----------

.. code-block:: python

    # settings.py
    INSTALLED_APPS = [
        ...
        "hitcount",
    ]

    # urls.py
    urlpatterns = [
        ...
        path("hitcount/", include("hitcount.urls", namespace="hitcount")),
    ]

.. code-block:: bash

    python manage.py migrate

Then count and display hits in a template, no JavaScript library required:

.. code-block:: html+django

    {% load hitcount_tags %}
    {% get_hit_count for post %} views
    {% insert_hit_count_js for post %}

How this was built
------------------
Developed agentically with Claude Code: I set the scope and plan, the agent
implemented each step, and I reviewed every change and ran the full test suite,
including real-browser tests, before committing.

Documentation
-------------
Upstream docs still apply for basic usage: `<https://django-hitcount.readthedocs.io>`_
(they don't cover the 2.0.0 changes yet).

Source code and issues
----------------------
`<https://github.com/tvoiugas/django-hitcount-ng>`_. Please report bugs in this fork's
`issue tracker <https://github.com/tvoiugas/django-hitcount-ng/issues>`_, not upstream.
