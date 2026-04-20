

Demo Page:

Contents:
1) Dataset Examples(Section 1 to Section 4)
2) Editing Performance(Section 5 to Section 12)
3) Generalizability(Section 13): Different Number of Sounding Source and Multi-Object Removal

Please find all sounding videos in our ZIP folders using the video paths we provided.

## Dataset Examples:

From section 1 to section 4, we present several paired examples from SAVEBench with our dataset pipeline. 

### Section 1:
<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 1 Target<br/>Object: guitar</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 2 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 2 Target<br/>Object: speaker</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-65Ee58UCQw/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-65Ee58UCQw/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-bfIrdu5yEo/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-bfIrdu5yEo/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 3 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 3 Target<br/>Object: man</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 4 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 4 Target<br/>Object: two-stroke engine</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-gNn39_SfMM/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-gNn39_SfMM/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/audioset_balanced_train_5gO1h5yQUpQ_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/audioset_balanced_train_5gO1h5yQUpQ_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 5 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 5 Target<br/>Object: engine</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/audioset_eval_ukXFtz6kgI4_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/audioset_eval_ukXFtz6kgI4_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

### Section 2:
<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 1 Target<br/>Object: violin</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 2 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 2 Target<br/>Object: machine</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-il1SY0ZSi8/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-il1SY0ZSi8/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-a4Z0Xi4K18/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-a4Z0Xi4K18/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 3 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 3 Target<br/>Object: cat</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-f3amaXRaHs/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/-f3amaXRaHs/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 5 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 5 Target<br/>Object: hairdryer</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 6 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 6 Target<br/>Object: motorcycle</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/audioset_eval_-qfsR2ZEUcw_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/audioset_eval_-qfsR2ZEUcw_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/kling_nonmotorizedlandvehicle_10921/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionA/dataset_pair/kling_nonmotorizedlandvehicle_10921/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

### Section 3:
<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 1 Target<br/>Object: guitar</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 2 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 2 Target<br/>Object: plow</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/-24qhP-qEQ0/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/-24qhP-qEQ0/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_3L8swdSZj5w_10.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_3L8swdSZj5w_10.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 3 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 3 Target<br/>Object: person</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 4 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 4 Target<br/>Object: man</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_7GvM1ZhcbdY_10.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_7GvM1ZhcbdY_10.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_98UFwLGP2dM_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_98UFwLGP2dM_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 5 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 5 Target<br/>Object: mop</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 6 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 6 Target<br/>Object: pink toy microwave</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_apkXWaneA9E_390.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_apkXWaneA9E_390.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_CTFoGCpCScY_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_CTFoGCpCScY_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

### Section 4:
<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 1 Target<br/>Object: microphone</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 2 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 2 Target<br/>Object: snowplow</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_1p9rsIR1ezk_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_1p9rsIR1ezk_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_mechanisms_9204/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_mechanisms_9204/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 3 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 3 Target<br/>Object: Mercedes-Benz car</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 4 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 4 Target<br/>Object: wooden table</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_motorvehicleroad_25261/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_motorvehicleroad_25261/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_powertool_23510/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_powertool_23510/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 5 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 5 Target<br/>Object: train</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 6 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 6 Target<br/>Object: keyboard</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_railtransport_46426/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_railtransport_46426/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_typing_27039/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_typing_27039/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>



## Editing Performance

In the following section, we present several examples with our audio-visual editor(SAVE).

### Section 5:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/audioset_balanced_train_-z47zN0YyE4_420.000/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours): 
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: fire truck</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/audioset_balanced_train_-z47zN0YyE4_420.000/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

### Section 6:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/audioset_eval_aXV-yaFmQNk_70.000/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: man</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/audioset_eval_aXV-yaFmQNk_70.000/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>


### Section 7:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/kling_explosion_2210/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: fireworks</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/kling_explosion_2210/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>


### Section 8:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/kling_motorvehicleroad_20512/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: motorcycle</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionA/edit_result/kling_motorvehicleroad_20512/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

### Section 9:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/-fDcLLON3zs/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: alarm clock</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/-fDcLLON3zs/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

### Section 10:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: plow</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

### Section 11:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/kling_aircraft_22329/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: airplane</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/kling_aircraft_22329/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

### Section 12:

Source:
<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/kling_mechanisms_9147/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

Output (SAVE - Ours):
<div style="text-align: center; margin-bottom: 30px;">
  <strong>Target Object: bulldozer</strong>
  <br><br>
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/kling_mechanisms_9147/save/video_audio_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>


## Generalizability

### Section 13:
#### Different Number of Sounding Source

In this example, unlike the case where the sounding video contains two objects and we want to remove one of them, we have only one sounding object in both the audio and the video, and we want to remove this sounding object from both the video and the audio.

---
Target Object to remove: tree

Source:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/single_object/tree_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

Output:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/single_object/tree_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

---

Target Object to remove: orange

Source:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/single_object/orange_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

Output:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/single_object/orange_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

---
Target Object to remove: table

Source:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/single_object/table_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

Output:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/single_object/table_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>


#### Multi-Object Removal

Target Object to remove: Cat and Dog

Source:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/multi_object/cat_dog_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

Output:
<td style="text-align: center;">
  <video width="320" height="240" controls>
    <source src="general/edit_result/multi_object/cat_dog_generated.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</td>

