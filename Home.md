# Welcome to the unnamed factory game wiki!

    void Update_Animation(
    bool shouldFreeze = false)
  {
    if(animator.isActiveAndEnabled == false)
    {
      return;
    }

    animator.SetFloat("Speed", shouldFreeze ? 0 : player.myBody.velocity.magnitude);
    animator.SetBool("isGrounded", shouldFreeze ? false : player.feet.isGrounded);
    animator.SetBool("isClimbing", shouldFreeze ? false : player.ladderMovement.isOnLadder);
    animator.SetBool("hasWeapon", shouldFreeze ? false : player.currentWeapon != null);
  }


This game is still very much a work in progress.  See [[Features]] for more on what we have so fare.

[[View the Source]] (and Test Build)

[Dev Blog](https://www.youtube.com/playlist?list=PLD_n_feSn9l1Ab0WZcdHNxPr5t88-ySqM)

Please chime in if you have suggestions or would like to help.  Overtime we'll make it easier to join in.

Don't forget to visit us on Twitch to see how the game is made: https://www.twitch.tv/hardlydifficult


Design docs:
* Current Design Doc: https://docs.google.com/document/d/1OByq3hn8y3uXgSqt-EByhrCR8kiOKB6kbZkjbJDeF-0/edit
* https://docs.google.com/document/d/1-CRjcGhLi2M1lGkD_b4yCGljW33xbiSbpOQlHmZlxtY/edit?usp=sharing