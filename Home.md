Skip to content
 Enterprise
Search or jump to…

Pull requests
Issues
Explore
 
@daesoon-choi 
1
00daesoon-choi/Interview 
 Private
 Code Issues 0 Pull requests 0
 ZenHub Projects 0 Wiki Insights Settings
Interview/app/src/main/java/com/cmcmcmcm/interview/MainActivity.kt
@daesoon-choi daesoon-choi first commit
6b17ea6 2 hours ago
52 lines (34 sloc)  889 Bytes
  
package com.cmcmcmcm.interview

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.util.Log
import java.lang.ref.WeakReference

class MainActivity : AppCompatActivity() {

    private val TAG = "tag"

    private var isDone = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        Thread(Runnable {
            DoSomething.doo(100) {
                isDone = true
            }
        }).start()

        Log.d(TAG,"log")

    }
}

object DoSomething {

    var k: Float = 0f
    var l: Int? = 0

    fun doo(n: Int, done: () -> Unit) {

        for ( i in 1..n ) {
            k += i
            doSomething()
        }

        l = k.toInt()

        done.invoke()

    }

    private fun doSomething() {
        Thread.sleep(1000)
    }
}

© 2020 GitHub, Inc.
Help
Support
API
Training
Blog
About
GitHub Enterprise Server 2.19.6
