package com.afif.instagramclone

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // ==== STORY ====
        val storyRecyclerView = findViewById<RecyclerView>(R.id.storyRecyclerView)
        storyRecyclerView.layoutManager =
            LinearLayoutManager(this, LinearLayoutManager.HORIZONTAL, false)

        val storyList = listOf(
            Story("afif", R.drawable.gambar1),
            Story("dimas", R.drawable.gambar2),
            Story("rudi", R.drawable.gambar3)
        )
        storyRecyclerView.adapter = StoryAdapter(storyList)

        // ==== POST ====
        // nanti tinggal isi RecyclerView post seperti biasa
    }
}
