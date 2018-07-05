# Sample State

```
{
 entities: {
   cloudcasts: {
     1: {
       id: 1,
       title: "Mannequin Records Mixtape", 
       user_id: 12,
       audio_url: "https://sample_audio_url",
       audio_length: 1:02:56,
       show_image_url: "https://sample_image_url",
       description: "Selected by Alessandro Adriani for Berlin Community Radio..."
       genre_tag: "#electronic",
     }, 
     32: {
       id: 32,
       title: "Optimo - May 2018", 
       user_id: 56,
       audio_url: "https://a_second_sample_audio_url",
       audio_length: 2:00:18,
       show_image_url: "https://a_second_sample_image_url",
       description: "Optimo is JG Wilkes & JD Twitch; record label, and longstanding..."
       genre_tag: "#post-punk",
     }                
   },
   users: {
     8: {
       id: 8, 
       username: "LittleAnnieA",
       profile_img_url: "https://sample_profile_picture_url",
       cover_img_url: "https://sample_cover_picture_url",
       bio: "",
       country: "United States",
       city: "Brooklyn",
     },
     35: {
       id: 35, 
       username: "blixab",
       profile_img_url: "https://another_sample_profile_picture_url",
       cover_img_url: "https://another_sample_cover_picture_url",
       bio: "After making music for twenty-six years I can't pretend I don't know anything about it anymore.",
       country: "United States",
       city: "San Francisco",
     },
   }
 },
 ui: {
   loading: true/false,
   current_show_id: 47,
   elapsed_time: 47:36,
 },
 errors: {
   login: ["Invalid username or password"],
   audioUploadForm: ["Invalid audio format"]
 },
 session: { currentUserId: 67 }
}