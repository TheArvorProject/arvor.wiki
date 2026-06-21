`nsm`,NextFerret Snapshot Manager or Previously NF-Tree is the Snapshot Manager of Arvor/Armvor Linux.

it is build upon XFS and LVM (4.1+) or BTRFS (1.3 - 4.0) and made on C.

it is simple and has a clear syntax:

<img width="721" height="164" alt="nsm working on arvor linux 4.1 GNOME" src="https://github.com/user-attachments/assets/5d8b3803-aa1c-4a35-8d86-9a15db39b8fa" />

Although being just a simple snapshot manager,it is the core tool behind `napt`.it haves a snapshot quota,if you make more than 6 snapshots,it deletes the older ones.