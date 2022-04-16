Welcome to the munge-bash wiki!

**What is this project?**

This is an attempt at making modding for Pandemic's Star Wars Battlefront II (2005) accessible to users of Linux systems by adding bash scripts that run all of the munge/clean operations.

**Why though?**

Because I am a Linux user who wants to be able to mod SWBFII/05 in an environment that I'm comfortable working in. I don't hate Windows, but between the two I greatly prefer developing on Linux. Hopefully other people will find this useful too, but if not that's okay.

It turns out that SWBFII (the game client) runs fine on Linux under Steam Proton. The executables that make up the foundation of the modtools also run fine on Linux, under Wine. The problem lies in the thousands of lines of Windows batch scripts that tell those modtools executables what operations to perform. For some reason they don't work correctly in Wine, and this is the reason why running the Visual Munge executable (the main modtools GUI tool found in the `data_ABC/_BUILD` directory) fails.

**How does it work?**

This project aims to replace all of the batch scripts with bash scripts that perform exactly the same functions. It's not a very creative solution, I know, but I view it as a way for me to learn the existing system so that I can potentially improve or extend it in the future if desired.

**How do I use it?**

1. Have a Linux distro that can run the game client and Wine
2. Have bash (doesn't have to be your default shell, I'm a zsh user myself)
3. Have Wine, preferably with a WINEPREFIX set up for the modtools already
4. Clone the repository into `data_ABC/_BUILD`, or clone it somewhere else and copy the files into that directory manually
5. Check the README for instructions on how to run the most common munge/clean operations, or run individual `.sh` files manually if you want finer control

# Checklist

Below is a checklist of every batch file involved in the munge/clean processes, as far as I am aware. Note that crossed-off items are files that are written, but not necessarily fully tested yet.
<details>
  <summary>
    File Checklist
  </summary>

* clean
* ~munge~
* pc_clean
* ~pc_munge~
* clean_all
* munge_all
* ~Common~
  * ~clean~
  * ~merge_localize~
  * ~munge~
  * ~munge_fpm~
  * ~munge_sprites~
* Load
  * clean
  * munge
* ~Shell~
  * ~clean~
  * ~munge~
* ~Sides~
  * ~clean~
  * ~munge~
  * ~munge_fpm~
  * ~munge_side~
  * ~SIDE~
    * ~clean~
    * ~munge~
* Sound
  * clean
  * munge
* Worlds
  * clean
  * munge
  * munge_world
  * WORLD
    * clean
    * munge
</details>