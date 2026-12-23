################
Graph Migrations
################

Graph migrations version the graphs an Arches application owns, the way Django migrations
version schema (`#9054 <https://github.com/archesproject/arches/issues/9054>`_). Edit a graph in
the Graph Designer, publish it, and generate a migration for what changed from the graphs in your
database.

Graph migrations are available in Arches 8.2 and later. Three commands manage them:

``makegraphmigrations``
    Generates graph migrations from the graphs in the database.
``migrategraphs``
    Applies them.
``showgraphmigrations``
    Lists them.

See :ref:`managing graph migrations` in the Command Line Reference for their options.


Adopting Graph Migrations
=========================

#. Bring each graph under your application. Its first migration describes the whole graph:

   .. code-block:: bash

       python manage.py makegraphmigrations <app_label> --graph <graph slug or id>

   Export each of those graphs into ``pkg/graphs/`` (branches into ``pkg/graphs/branches/``) and
   commit the files with that first migration: ``load_package`` still installs them on a fresh
   install, so they must match the migration that records them.

   .. code-block:: bash

       python manage.py packages -o export_graphs -d <app_dir>/pkg/graphs/resource_models -g <graphid>

   ``--graph`` is needed once per graph, and can be repeated. After that nothing is exported:
   publish changes in the Graph Designer and run ``python manage.py makegraphmigrations <app_label>``.
   It refuses while a graph has unpublished changes, or this database has unapplied graph
   migrations.

   ``makegraphmigrations`` records the schema migration as applied on the database it was made
   from, which already has those changes. Then apply the data migration written alongside it, which
   brings existing tiles in line:

   .. code-block:: bash

       python manage.py migrategraphs <app_label>

   Commit ``<app_label>/migrations/graph_migrations/`` with the rest of your application.

#. Apply graph migrations everywhere else:

   .. code-block:: bash

       python manage.py migrategraphs <app_label>

   A database that installed the graphs with ``packages -o load_package`` already has some of what
   the migrations create, so those must be recorded rather than run. ``migrategraphs`` works out
   which, and refuses with the exact commands to run in order, for example:

   .. code-block:: bash

       python manage.py migrategraphs <app_label> 0001_schema_<name> --fake
       python manage.py migrategraphs <app_label>

   ``load_package`` is still how a fresh install gets ontologies, widgets, card components and the
   rest of what graphs point at. Keep the graph files in ``pkg/graphs/`` as they were at adoption:
   they are the baseline those commands record.

#. Plan a maintenance window before running ``migrategraphs`` on a large database.

   Each change is generated as two migrations: a schema migration that rewrites and republishes
   the graph, and a data migration that brings existing tiles in line and then moves resources onto
   the new publication. **Until the data migration finishes, the resource editor shows those
   resources read-only**, which on a database with millions of tiles lasts as long as the backfill.

   The data migration runs outside a transaction and selects work by tile content, so it can be
   interrupted and re-run, skipping tiles already migrated. Its batch size is written into the
   generated file and can be edited before running.

   After each run, ``migrategraphs`` prints the command that reindexes the resource models it
   changed. Run it, or search results will reflect the old graph.


Limitations
===========

Graph migrations carry graph rows: nodes, nodegroups, edges, cards and card widgets. Functions
such as primary descriptors, card constraints, resource-to-resource constraints and resource
instance lifecycles still come from ``load_package``.

Reversing a migration that added a node drops the values entered for it. Reversing one that
deleted a node or nodegroup brings back the graph rows, but not the values or tiles it deleted.

Moving a nodegroup under a different parent deletes the tiles whose parent tile no longer fits, as
publishing in the Graph Designer does, and reversing the move leaves the tiles under the new parent
misparented.

A changed default value does not rewrite stored values; ``makegraphmigrations`` warns when one
changes.

``migrategraphs --database`` applies migrations to that database, but graph publication still
writes to the default database, and no reindex command is printed.
