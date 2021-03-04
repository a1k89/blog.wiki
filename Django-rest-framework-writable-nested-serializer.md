### Prepare
* You have a Django and Django rest framework
* You have `User` with `Profile` as `one-to-one` relations
* You have `UserSerializer`:
```python
class UserProfileSerializer(serializers.ModelSerializer):
    class Meta:
        model = UserProfile
        fields = [
            'experience',
            'rate',
        ]

        read_only_fields = [
            'rate',
        ]

class UserSerializer(serializers.ModelSerializer):
    avatar = ImageBase64Field(required=False)
    profile = UserProfileSerializer(required=False)
   
    class Meta:
        model = User
        fields = [
            'uid',
            'first_name',
            'last_name',
            'profile'
        ]

        read_only_fields = [
            'uid',
        ]
```

### Problems
* You want to update `experience` field in user profile

### Solution
Add `update` method in your `UserSerializer` class
```python
class UserSerializer(serializers.ModelSerializer):
    ...
    ...
  
    def update(self, instance, validated_data):
        if validated_data.get('profile'):
            profile_data = validated_data.get('profile')
            profile_serializer = UserProfileSerializer(data=profile_data)

            if profile_serializer.is_valid():
                profile = profile_serializer.update(instance=instance.profile,
                                                    validated_data=profile_serializer.validated_data)
                validated_data['profile'] = profile

        return super().update(instance, validated_data)

```

