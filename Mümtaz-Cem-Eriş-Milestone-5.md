# The add-delete-update-select operations of a new entity whose name is IMGPOSTS are added. MODERATORS and IMGPOSTS are connected by a foreign key which is MODID. MODID is primary key (ID) of MODERATORS and foreign key of IMGPOSTS. Entities can be checked below.
![entities](https://s17.postimg.org/x53k8fkbz/entities.jpg)

* After initialization of the database (http://itucsdb1603.mybluemix.net/initmods), two new moderators will be added in order to add new image posts.
![newmods](https://s17.postimg.org/ov254kd7j/newmods.jpg)
* Here moderator whose name is cem has ID of 1 and mod eris has ID of 2.
* Now a few image posts can be added(add operation of IMGPOSTS.
![newimage](https://s13.postimg.org/m0fu4cl6f/newimage.jpg)
* Moderator cem is now added a new image with the name of "newimage.jpg".
* This time moderator eris will add a new image.
![secimage](https://s15.postimg.org/dsxm0kp1n/secimage.jpg)
* Delete operation of IMPOSTS.
![del](https://s14.postimg.org/j5fc99ha9/del.jpg)
* Update operation of IMPOSTS.
![update](https://s11.postimg.org/6wypxc2j7/update.jpg)
* All related .py files and .html files to IMPOSTS and MODERATORS can be observed in github code section.
