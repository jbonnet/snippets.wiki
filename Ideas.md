This page covers ideas we might one day consider as User Stories for this product.

1. Could `snippets` be **e-mail messages**?
    * **Pros:**
        1. any snippet could be emailed at the click of a button;
    * **Cons:**
        1. clutter!
1. Could we reuse the [Single file Rails applications](https://christoph.luppri.ch/articles/2017/06/26/single-file-rails-applications-for-fun-and-bug-reporting/) idea (the whole file is [here](https://gist.github.com/clupprich/0e8b816883ca4dac6b7632a9e8351c48))?
1. How to use [Active-Record's self joins](https://medium.com/@jbmilgrom/active-record-many-to-many-self-join-table-e0992c27c1e?source=emailShare-d4f25141ead6-1510171425);
1. Use default scopes for snippets' index with `default_scope order('updated_at DESC')`
    * this became deprecated (and it seems to belong to Ruby-on-Rails), so I've implemented it with `<model>.order updated_at: :desc`