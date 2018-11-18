Welcome to the Rocket-man wiki!

`musicSwitch.setOnClickListener(new View.OnClickListener(){
            @Override
            public void onClick(View v) {
                musicState = !musicState;
                musicSwitch.setChecked(musicState);
                SharedPreferences.Editor editor = preferences.edit();
                editor.putBoolean("music_Switch", musicState);
                editor.apply();

            }
        });`
