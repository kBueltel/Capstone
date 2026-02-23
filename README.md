# Capstone
Repo for Magnus Veterans Foundation

import androidx.compose.runtime.*
import androidx.compose.material3.*

@Composable
fun FirstName() {
    //Created the variable to hold the text
    var textState by remember {mutableStateOf("")}
    //The Text Field UI Component
    TextField(
        value = textState, //Tells the field what to show
        onValueChange = {newText ->
        textState = newText  //Updates the state when the user types
       },
    label = {Text("First Name")},
    placeholder = {Text("e.g.Kenneth)}
)
}

@Composable
fun FirstName() {
//Created the variable to hold the text
var textState by remember {mutableStateOf("")}
//The Text Field UI Component
TextField(
value = textState, //Tells the field what to show
onValueChange = {newText ->
textState = newText  //Updates the state when the user types
},
label = {Text("First Name")},
placeholder = {Text("e.g.Kenneth)}
)
}
     

    


    