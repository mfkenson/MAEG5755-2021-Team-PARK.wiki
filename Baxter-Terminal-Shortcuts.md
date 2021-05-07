My personal preference to put those alias into $HOME/.bashrc.

```
export MY_WORKSPACE_HOME=$HOME/5755_ws
alias sb='source $HOME/.bashrc'
alias sw='source $MY_WORKSPACE_HOME/devel/setup.sh'
alias baxter_home='cd $MY_WORKSPACE_HOME/'
alias baxter_sim='cd $MY_WORKSPACE_HOME && ./baxter.sh sim'
alias baxter_world='roslaunch baxter_gazebo baxter_world.launch'
alias baxter_enable='rosrun baxter_tools enable_robot.py -e'
alias baxter_unstuck='rosrun baxter_tools tuck_arms.py -u'
```