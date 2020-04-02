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
