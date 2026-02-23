# Capstone
Repo for Magnus Veterans Foundation
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.gestures.detectDragGestures
import androidx.compose.foundation.layout.*
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.unit.dp

@Composable
fun SignaturePad() {
    //Store what user draws
    val path = remember {mutableStateOf(Path())}
    column(modifier = Modifier.padding(16.dp)) {
        Text("Sign below:")
    // Drawing area
    Box (
        modifier = Modifier.fillMaxWidth()
        .height(300.dp)
        .background(Color.LightGray.copy(alpha = 0.3f)))
        .pointerInput(Unit){
            detectDragGestures(
                onDragStart = {offset ->
                    path.value.moveTo(offset.x, offset.y)
                },
                onDrag = {change,_->
                    path.value.lineTo(change.position.x, change.position.y)
            //Force recomposition
                    val newPath = Path().apply{addPath(path.value)}
                    path.value = newPath
            }
        )  
    }
){
    Canvas(modifier = Modifier.fillMaxSize()) {
        drawPath(
            path = path.value,
            color = black,
            style = Stroke(width = 5f, cap = StrokeCap.Round)
        )
    }
}
Spacer(modifier = Modifier.height(16.dp))