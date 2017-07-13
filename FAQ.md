## What is a CTF? 

CTF, which stands for “Capture the Flag,” is a computer-based competition used to teach information security skills through hands-on experience. Players earn points and gain control of the game map by completing tasks with their team that identify potential threats, and secure computers and networks against virtual attacks. Because learning attack techniques is often the best way to learn how to protect against them, CTFs teach both defense and offense skills. Points are awarded to teams on the basis of speed and accuracy. At the end of the allotted time, the team with the most points is declared the winner.

## Why did Facebook create the FBCTF Platform?

The current demand for information security talent far outweighs the supply of qualified candidates. The U.S. Bureau of Labor Statistics predicts more than two thirds of the 1.4 million security jobs needed by 2020 will go unfilled due to the insufficient pool of college graduates with the necessary experience and skill. Much of this is due to the lack of exposure students receive to computer science and security principles until they reach college.

CTFs are a proven resource for teaching and demonstrating practical application of security concepts students learn in the classroom. Across the world, many students already participate in similar competitions, but the barrier of entry remains far too high for most educational organizations to run their own programs. By providing an Open Source resource for all to leverage, Facebook is making it easier for these organizations to teach security skills to students in a safe, legal, and meaningful way.

## Who should use the FBCTF platform?

The platform was built with education and competition organizers in mind. Dozens of high school and college-level student clubs, national competition organizations, educational institutions, and industry groups have already run successful competitions using the Facebook CTF platform.

## What kind of license does the FBCTF platform utilize?

Facebook CTF is provided with a Attribution-Non Commercial Creative Commons (CC BY-NC 4.0) License. Please read the full license here and you can learn more about the Creative Commons license here.

## How do I use Facebook's CTF?

* Organize a competition. This can be with as few as two participants and up to several thousand. Players can participate in-person, online, or a combination of the two. 
* Follow the setup instructions in GitHub repo to spin up the platform infrastructure. 
* Enter challenges into Admin Panel. For a step-by-step guide, please see the [demo_levels](https://github.com/facebook/fbctf/tree/master/demo_levels) file in this repo. 
* Register participants in teams
* Hack away!

## Where can I find challenges for the FBCTF platform?

The FBCTF team maintains a private repository of challenges, designed for the collegiate level. These challenges include areas such as reverse-engineering, forensics, web application security, cryptology, and basic system administration.

You can request access to these challenges by contacting ctf@fb.com with your GitHub username and background on your event. Demo starter levels for the platform are located here.

For samples of challenges and quizzes, please see the [demo_levels] (https://github.com/facebook/fbctf/tree/master/demo_levels) file in this repository.

## How do I obtain assistance with FBCTF?

Start by looking through the provided documentation:

* [Readme](https://github.com/facebook/fbctf/blob/master/README.md)
* [Frequently Asked Questions](https://github.com/facebook/fbctf/wiki/FAQ)
* [Challenge Overview](https://github.com/facebook/fbctf/wiki/FBCTF-Challenge-Overview)

Remember that if you are having an issue, chances are high that somebody else has experienced it in the past. Search through the [GitHub FBCTF Issues section](https://github.com/facebook/fbctf/issues).

Examine your installation and operational logs. At times these logs will provide a clear answer to your issue. Look through the following logs, and note any anomalies:

* /var/log/hhvm/error.log
* /var/log/nginx/error.log
* Output of provision.sh script

If you still cannot find any information to resolve your issue, please post under the [GitHub FBCTF Issues section](https://github.com/facebook/fbctf/issues). When posting your issue, ensure you include as much information as possible. This will assist developers with tracking down and resolving your issue. Include the following information in your post:

* Informative and Concise Subject for your Issue
* Current version of FBCTF installed (commit head)
* System and Installation details, such as the Linux distribution used, and installation method you chose.
* Detailed description of the problem. Include steps to reproduce the problem when possible.
* Screenshots to help describe the problem when appropriate.
* Relevant output from any logs examined above.
* All steps you have taken to resolve the issue.


