using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Fusion;

public class MovementControl : NetworkBehaviour 
{
    private CharacterController characterController;
    public float velocity = 5f;
    public Animator animator;
    public void Awake()
    {
        characterController = GetComponent<CharacterController>();
    }
    public override void FixedUpdateNetwork()
    {
        if (HasStateAuthority)
        {
            float horizontal = Input.GetAxis("Horizontal");
            float vertical = Input.GetAxis("Vertical");

            Vector3 direction = new Vector3(horizontal, 0, vertical);
            if (direction.magnitude > 0.1f)
            {
                //movimento do personagem
                characterController.Move(direction * velocity * Runner.DeltaTime);
                //rotacao do personagem
                transform.rotation = Quaternion.LookRotation(direction);
                //animacao do personagem
                animator.SetBool("Run" , true);
            }
            else
            {
                animator.SetBool("Run", false);
            }
        }
    }
}
