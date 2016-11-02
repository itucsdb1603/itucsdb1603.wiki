# ** The basic insert-delete-update-select moderators operations**

![Start](https://s15.postimg.org/ugmht6rl7/start.jpg)
* This is what the default page looks like. There is no data in the database.
* After initialization of the database (http://itucsdb1603.mybluemix.net/initmods), the operations can be done.

## * First moderator will be **inserted**.
![FirstInsert](https://s12.postimg.org/sbqqmv5h9/add1.jpg)

* First moderator is added.
![firstModAdded](https://s13.postimg.org/qy8madf93/firstmodadded.jpg)

## * After more moderators have been added, **update** operation will be done.
![4mods](https://s12.postimg.org/6kzfvybbh/4mods.jpg)
![update](https://s14.postimg.org/mtb4lvm41/update.jpg)
![updated](https://s16.postimg.org/sp6ajunsl/updated.jpg)
* Moderator "cem" is updated with new name "ataberk" as can be seen from the screenshots.

## * Finally **delete** operation will be performed.
![delete](https://s14.postimg.org/dvnjslrw1/delete.jpg)
![deleted](https://s13.postimg.org/jlzg6hg87/deleted.jpg)
* "strokes" has been deleted.

## * In remove function in handlers.py, it can be observed that **select** operation is up and running.
![select](https://s15.postimg.org/cu0c6e263/select_Operation.jpg)


### All these operations can be checked from the functions inside of "handlers.py"(mod_add_page(), mod_update_page() etc.).