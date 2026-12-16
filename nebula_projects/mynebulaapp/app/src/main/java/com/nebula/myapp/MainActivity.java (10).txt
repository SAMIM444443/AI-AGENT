package com.nebula.myapp;

import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private int tapCount = 0;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        TextView title = findViewById(R.id.tvTitle);
        TextView status = findViewById(R.id.tvStatus);
        Button actionBtn = findViewById(R.id.btnAction);

        if (title != null) {
            title.setText("Nebula Dashboard");
        }

        if (actionBtn != null && status != null) {
            actionBtn.setOnClickListener(v -> {
                tapCount++;
                status.setText(AppUtils.formatLaunchStatus(tapCount));
            });
        }
    }
}