**Concerns when working on Curate and Sufia 7:**

---

`/tmp/minter-state` file - deleting it whenever you are switching from Sufia development to Curate (app or gem) development. It doesn't look like it's a yaml file anymore, and the libraries in Curate are expecting it to be.

---

After an error while running the engine_cart generate, I had to edit `/tasks/noid.rake` thusly to get it to work (replace the gem path accordingly):

```diff
-load "#{af_noid.gem_dir}/lib/tasks/noid_tasks.rake"
+load "/Users/vanmiljf/.rvm/gems/ruby-2.3.1@sufia-dev/gems/active_fedora-noid-1.1.1/lib/tasks/noid_tasks.rake"
```

---