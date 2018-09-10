your prefabs should be as i showed you on skype.
drag drop and work...write all the necessary null check and refeneces and read the related code

image

We are assigning the properties over the prefab
image

Check this to understand what is different ( if you have ideas that are better please tell us )
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class UIManager : MonoBehaviour {

//Variables
Image TipsImage;
Image FisrtPost;
Image LastPost;
Button closeBTN;
Vector3 center;
public int speed;
float step;
bool closed;

public float delayTimeToCloseTipsBGs;

//enum
enum ChildObject{baclckBG = 1,TipsImage = 2, FisrtPost = 3, LastPost = 4};
enum TipsPanelObject{InsidePanel = 0};
enum InsidePanel{CloseBTN = 1};
// Use this for initialization
void Start () {
	TipsImage = transform.GetChild ((int)ChildObject.TipsImage).GetComponent<Image>();
	FisrtPost = transform.GetChild ((int)ChildObject.FisrtPost).GetComponent<Image>();
	LastPost = transform.GetChild ((int)ChildObject.LastPost).GetComponent<Image>();
	closeBTN = transform.GetChild ((int)ChildObject.TipsImage)
		.GetChild((int)TipsPanelObject.InsidePanel).GetChild((int)InsidePanel.CloseBTN).GetComponent<Button>();
	closeBTN.onClick.AddListener(closeFuntion);

	closed = false;
	TipsImage.rectTransform.position = FisrtPost.rectTransform.position;
	TipsImage.gameObject.SetActive (true);
}

// Update is called once per frame
void Update () {
	interPanel ();
}

void interPanel(){
	step = speed * Time.deltaTime;
	Vector3 currentP = TipsImage.rectTransform.position;
	center = new Vector3 (Screen.width/2,Screen.height/2,0);
	Vector3 finalPos = LastPost.rectTransform.position;
	if(!closed)
	TipsImage.rectTransform.position = Vector3.MoveTowards (currentP,center,step);
	else if(closed)
		TipsImage.rectTransform.position = Vector3.MoveTowards (currentP,finalPos,step);
}

public GameObject gameObjectToActivate;
public GameObject background;
public GameObject blackBG;
public void closeFuntion(){
	closed = true;
    //gameObjectToActivate.SetActive(true);
    Invoke("delayForClose", delayTimeToCloseTipsBGs);
}

private void delayForClose()
{
    if (background!=null ) {
        background.SetActive(false);
    }
    if (blackBG!=null) {
        blackBG.SetActive(false);
    }
}