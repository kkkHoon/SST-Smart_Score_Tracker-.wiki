## **Sample code** 
```
private void update_view(View view, int position) throws Exception{
        user_info user_data = (user_info) getItem(position);
        if (user_data == null)
            throw new Exception();

        ProgressBar progressBar = (ProgressBar) view.findViewById(R.id.progressBar);
        TextView textView = (TextView) view.findViewById(R.id.score_info);
        ImageButton imageButton = (ImageButton)view.findViewById(R.id.user_info);
        Timer personal_timer = (Timer)view.findViewById(R.id.item_timer);

        if(user_data.getTurn()){ // playing
            if(imageButton.getDrawable() == null || !imageButton.getDrawable().equals(playing)) {
                if(Build.VERSION.SDK_INT >= 16)
                    imageButton.setBackground(playing);
                else
                    imageButton.setBackgroundDrawable(playing);
                long value = user_data.getBase_value();
                //user_data.setPlus_time((elapsedRealtime() - user_data.getStop_time()));
                personal_timer.setBase(value);
                personal_timer.start();
            }
        }
        else{
            if(imageButton.getDrawable() == null || !imageButton.getDrawable().equals(waiting)) {
                if(Build.VERSION.SDK_INT >= 16)
                    imageButton.setBackground(waiting);
                else
                    imageButton.setBackgroundDrawable(waiting);
                long value = user_data.getBase_value() + (elapsedRealtime() - user_data.getStop_time());
                //user_data.setPlus_time((elapsedRealtime() - user_data.getStop_time()));
                personal_timer.setBase(value);
                personal_timer.start();
                personal_timer.stop();
            }
        }
```
Chronometer class is in ListView. So, whenever listview is refreshed(even scrolled),  
Chronometer base became current time(__initialized to 00:00__)  
so, I should have to adjust each chronometer's base value using __base_value and stop_time field__  