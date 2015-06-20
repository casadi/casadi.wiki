How to run travis locally?

 * `sudo apt-get install docker.io`
 * `sudo usermod -aG docker  myname`
 * `git clone https://github.com/DanielG/travis-run`
 * export PATH=$PATH:~/travis-run
 * got to the casadi source directory
 * `travis-run create`
 * `travis-run`